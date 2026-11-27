# Chapter 14 Interview Preparation — The Linux Device Model

## Beginner Questions

### 1. What is a `kobject` in the Linux kernel, and why is it almost never allocated standalone?
**Answer:**
`struct kobject` is the fundamental building block of the Linux Device Model. It provides atomic reference counting, `sysfs` directory representation, hierarchical linking (`parent`/`kset`), and hotplug (`uevent`) generation. It is never allocated standalone because it exists to provide these services to a larger domain-specific structure (such as `struct cdev`, `struct device`, or `struct device_driver`). In C, this is achieved by embedding `struct kobject` inside the parent structure and using `container_of()` to recover the parent pointer from a `struct kobject *`.

### 2. What is `sysfs`, and how does it relate to `kobject`s?
**Answer:**
`sysfs` (mounted at `/sys`) is an in-memory virtual filesystem that exports the kernel's device model to user space. Every directory in `sysfs` corresponds to a `kobject` in the kernel, and every regular file inside that directory corresponds to a `struct attribute` (or `bin_attribute`) belonging to that `kobject`.

### 3. What is the difference between `/sys/devices`, `/sys/bus`, and `/sys/class`?
**Answer:**
- **`/sys/devices`:** Represents the physical/topological hierarchy of devices (e.g., which PCI device sits on which PCI bridge).
- **`/sys/bus`:** Organizes devices and drivers by bus type (e.g., `pci`, `usb`), containing `devices/` and `drivers/` subdirectories with symlinks into `/sys/devices`.
- **`/sys/class`:** Organizes devices by *function* (e.g., `net`, `input`, `tty`), regardless of how they are physically connected.

---

## Intermediate Questions

### 4. Why must every `kobject` (and `struct device`) have a `release()` method?
**Answer:**
A `kobject`'s lifetime is governed by reference counting, not by the module's `init`/`exit` lifecycle. User-space processes can hold an open file descriptor to a `sysfs` attribute file indefinitely, keeping the `kobject`'s reference count above zero even after `device_unregister()` or `kobject_del()` is called. Freeing the containing structure in `module_exit()` would cause a use-after-free kernel panic. The `release()` callback in `struct kobj_type` (or `struct device`) is invoked asynchronously only when the final reference is dropped via `kobject_put()`, making it the only safe place to `kfree()` the object.

### 5. Explain how `match()` and `probe()` work together when a device or driver is registered.
**Answer:**
1. When `device_register()` is called, the driver core adds the device to its bus's device list and iterates over all drivers registered on that `bus_type`, calling `bus->match(dev, drv)`.
2. `match()` checks bus-specific IDs (e.g., PCI vendor/device IDs) and returns `1` if compatible, `0` otherwise.
3. On a match, the driver core sets `dev->driver = drv` and calls `drv->probe(dev)`.
4. If `probe()` returns `0`, the binding succeeds and `sysfs` symlinks are created. If `probe()` returns a negative error code, the core continues searching for another matching driver.
The exact same `match()` -> `probe()` loop runs in reverse (iterating over all devices on the bus) when `driver_register()` is called.

### 6. Why did `udev` replace `devfs` in Linux 2.6?
**Answer:**
`devfs` placed device naming policy inside the kernel, required every driver to be modified to specify `/dev` paths, and struggled with dynamic major/minor numbers and large server configurations (10,000+ disks). `udev` moves naming policy to user space: drivers simply export major/minor numbers via `/sys/class/.../dev` and emit hotplug/`uevent` notifications; `udev` listens in user space and creates persistent `/dev` nodes according to user-configurable rules.

---

## Advanced Questions

### 7. What happens if you call `bus_for_each_drv()` inside a `bus_for_each_dev()` callback?
**Answer:**
It will **deadlock**. Both `bus_for_each_dev()` and `bus_for_each_drv()` acquire the bus subsystem's reader/writer semaphore (`rwsem`) for the duration of the iteration. Attempting to nest them—or calling functions that modify the bus (like `device_unregister()`) from inside the callback—will hang trying to re-acquire the same lock.

### 8. How does `request_firmware()` work internally without opening files from kernel space?
**Answer:**
Opening files directly from kernel space is error-prone and hardcodes policy (file paths) in the kernel. Instead, `request_firmware()`:
1. Creates `/sys/class/firmware/<dev_name>/` containing `loading`, `data` (a binary attribute), and `device` (symlink).
2. Emits a hotplug/`uevent` with `FIRMWARE=<name>`.
3. Sleeps (up to 10 seconds by default, configurable via `/sys/class/firmware/timeout`).
4. User space (`udev`/hotplug script) writes `1` to `loading`, streams the firmware binary into `data`, and writes `0` to `loading` (or `-1` to abort).
5. `request_firmware()` wakes up, returns the `struct firmware` buffer to the driver, which validates it, uploads it to hardware, and calls `release_firmware()`.

---

## Scenario-Based Questions

### 9. Scenario: Your PCI driver's `readl()` suddenly returns `0xffffffff` (`~(u32)0`) during normal operation. What happened and how should your driver handle it?
**Answer:**
On PCI/CardBus/PCMCIA, reading all-ones (`0xffffffff`) indicates that the hardware device was physically hot-unplugged before the bus's `remove()` callback could notify the driver. The driver must check for `result == ~(u32)0` in its I/O/handshake loops, abort pending operations, and return `-ENODEV` rather than treating `0xffffffff` as valid hardware register data.

### 10. Scenario: You need to load firmware from inside an interrupt handler or while holding a spinlock. Can you use `request_firmware()`?
**Answer:**
No. `request_firmware()` sleeps while waiting for user space, which is illegal in atomic context (interrupts or while holding a spinlock). You must use `request_firmware_nowait()`, which initiates the firmware request asynchronously and invokes your completion callback `cont(fw, context)` later when user space finishes loading it.

---

## Common Misconceptions to Avoid
- **Misconception:** "I can `kfree()` my device struct in `module_exit()` right after `device_unregister()`." -> **False.** User space may still hold a `sysfs` file open; always free in `release()`.
- **Misconception:** "A `kobject`'s `show()` method can return a multi-line table of 20 values." -> **False.** `sysfs` convention strictly requires one human-readable value per attribute file, bounded by `PAGE_SIZE`.
- **Misconception:** "I can hardcode firmware as a `static char[]` array in my GPL driver." -> **False.** This bloats the kernel, prevents updates, and causes GPL licensing violations.

## Key Points Interviewers Test
- `container_of()` and C-style inheritance via struct embedding.
- Reference counting (`kobject_get`/`kobject_put`) and asynchronous `release()`.
- The `bus_type` -> `match()` -> `probe()` binding flow.
- `sysfs` attribute rules (`PAGE_SIZE`, single value, `show`/`store` validation).
- `udev` vs `devfs` and `request_firmware()` vs `request_firmware_nowait()`.
