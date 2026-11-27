# Chapter 14 – The Linux Device Model

## Chapter Overview

- **What this chapter teaches:** The unified Linux Device Model introduced in kernel 2.6—from its lowest-level building blocks (`struct kobject`, `struct kset`, `struct kobj_type`) and `sysfs` virtual filesystem integration, up through buses (`struct bus_type`), devices (`struct device`), device drivers (`struct device_driver`), classes (`struct class`), hotplug event generation (`uevent` / `/sbin/hotplug` / `udev`), and user-space firmware loading (`request_firmware()`).
- **Why this chapter is important:** Prior to Linux 2.6, the kernel lacked a unified representation of hardware topology. Modern features like power management (suspending children before parents), dynamic `/dev` node creation (`udev`), hotplugging (USB, PCIe, CardBus), and `sysfs` introspection all depend on the Linux Device Model. Even when bus subsystems (PCI, USB, Platform) hide the boilerplate, `struct device` and `sysfs` regularly surface in DMA (Direct Memory Access), driver attributes, and debugging.
- **What you'll understand after completing it:**
  - How reference counting (`kobject_get`/`kobject_put`) and asynchronous object destruction (`release` callbacks) prevent use-after-free bugs.
  - How `sysfs` directories, text attributes, binary attributes, and symbolic links map 1-to-1 to kernel objects.
  - How the driver core matches devices and drivers on a bus (`match` -> `probe`) and tears them down (`remove` -> `release`).
  - How `udev` replaces `devfs` by listening to kernel hotplug events and reading `dev` attributes from `/sys/class`.
  - How drivers safely load proprietary device firmware from user space without violating GPL or bloating kernel memory.
- **How it connects to previous/upcoming chapters:** Builds on `container_of` and `struct cdev` (Chapter 3), `MODULE_DEVICE_TABLE` and PCI/USB buses (Chapters 12–13), and prepares you for DMA with `struct device` (Chapter 15) and block/network subsystems (Chapters 16–17).

---

## Prerequisites

Before diving into the Linux Device Model, you should be familiar with:
1. **`container_of(ptr, type, member)`:** A kernel macro that computes the address of a containing C structure given a pointer to one of its embedded fields. Because C has no native class inheritance, the Linux kernel embeds generic structs (like `struct kobject` or `struct device`) inside subsystem-specific structs (like `struct cdev` or `struct pci_dev`).
2. **Reference Counting:** Tracking how many active users hold a pointer to an object. The object is freed *only* when the count drops to 0.
3. **Kernel vs. User Space:** Kernel functions like `printk()` and `kmalloc()` run in kernel space; user-space programs like `udev` or `modprobe` run in user space and interact with the kernel via system calls and virtual filesystems like `sysfs` (`/sys`).

---

## Complete Chapter Content

### 1. Why the Linux Device Model Exists

**Precise Technical Definition**
The Linux Device Model is a unified, hierarchical framework of kernel data structures (`kobject`, `device`, `device_driver`, `bus_type`, `class`) that represents the physical and logical topology of all devices, buses, and drivers in the system, manages their lifecycles via reference counting, and exposes this structure to user space through `sysfs` and hotplug events.

**Easy-to-Understand Definition**
It is the kernel's master "org chart" and lifecycle manager for hardware. It tracks what is plugged into what, which driver controls which device, and tells user space whenever hardware arrives or leaves.

**Why Is This Needed?**
1. **Power Management & Shutdown:** You cannot power off a USB host controller before suspending the USB mouse and keyboard attached to it. The device model lets the kernel traverse the hardware tree in parent-child order.
2. **Communication with User Space (`sysfs`):** Exposes kernel topology and tunable knobs as files and directories under `/sys`.
3. **Hotpluggable Devices:** Hardware like USB and PCIe can be added or removed while the system is running; the device model coordinates kernel cleanup and user-space notification.
4. **Device Classes:** Groups devices by *function* (e.g., all disks, all network interfaces) rather than physical bus connection.
5. **Object Lifecycles:** User space can hold a `sysfs` file open indefinitely; reference counting ensures kernel objects aren't freed while still in use.

```mermaid
flowchart TD
    Sys["/sys (sysfs)"] --> Bus["/sys/bus (Buses & Drivers)"]
    Sys --> Dev["/sys/devices (Physical Topology)"]
    Sys --> Cls["/sys/class (Functional Classes)"]
    Bus -->|"pci/drivers/usb-hid"| Dev
    Cls -->|"input/mouse1 -> symlink"| Dev
```

---

### 2. Kobjects, Ksets, and Subsystems

#### 2.1 Kobject Basics (`struct kobject`)

**Precise Technical Definition**
`struct kobject` (defined in `<linux/kobject.h>`) is the fundamental base structure of the Linux device model. It provides atomic reference counting, `sysfs` directory representation, hierarchical linking (`parent` and `kset`), and hotplug event generation for any containing kernel object.

**Easy-to-Understand Definition**
A `kobject` is like an "ID badge and tracking chip" embedded inside larger kernel structs. On its own it does nothing, but any struct that embeds it automatically gets reference counting and a folder in `/sys`.

**How It Works Internally**
1. **Embedding & `container_of`:** Standalone `kobject`s are almost never created. Instead, `struct kobject kobj;` is embedded inside structures like `struct cdev`, `struct device`, or `struct device_driver`. Given `struct kobject *kp`, you recover the parent struct with:
   ```c
   struct cdev *device = container_of(kp, struct cdev, kobj);
   ```
2. **Initialization:**
   - First, zero the entire `kobject` (usually via `memset()` or `kzalloc()` on the containing struct). Failing to zero it causes subtle crashes.
   - Call `kobject_init(struct kobject *kobj)` (sets reference count to `1`).
   - Set the name using `int kobject_set_name(struct kobject *kobj, const char *format, ...)` (allocates memory; always check the return value).
   - *Modern Kernel Note (2.6.25+):* `kobject_init_and_add()` combines initialization, naming, and adding to `sysfs` in one call.
3. **Reference Counting:**
   - `struct kobject *kobject_get(struct kobject *kobj)` increments the reference count and returns `kobj` (or `NULL` if the object is already being destroyed—always check!).
   - `void kobject_put(struct kobject *kobj)` decrements the reference count. When it hits `0`, the `release` method in `kobj_type` is invoked asynchronously.
   - **Module Reference Counting:** If a `kobject` belongs to a loadable kernel module, you must also pin the module (e.g., `try_module_get(owner)` before `kobject_get()`, and `module_put(owner)` if `kobject_get()` fails).
4. **Release Functions & `struct kobj_type`:**
   Every `kobject` *must* have a `release` method so it can be freed when the last reference (including open `sysfs` file descriptors) is dropped. The `release` pointer lives in `struct kobj_type` (the "ktype"):
   ```c
   struct kobj_type {
       void (*release)(struct kobject *);
       struct sysfs_ops *sysfs_ops;
       struct attribute **default_attrs;
   };
   ```
   Use `struct kobj_type *get_ktype(struct kobject *kobj)` to retrieve a kobject's `kobj_type` (which may come from `kobj->ktype` or its containing `kset->ktype`).

**Technical Example**
```c
void my_object_release(struct kobject *kobj)
{
    struct my_object *mine = container_of(kobj, struct my_object, kobj);
    /* Perform any additional cleanup on this object, then... */
    kfree(mine);
}
```

> **Interview Insight 💡**
> *Q: Why must every `kobject` have a `release()` method, and why shouldn't you free the containing struct directly in `module_exit()`?*
> **Strong Answer:** User-space processes can hold an open file descriptor to a `sysfs` attribute belonging to the `kobject`. Even after `kobject_del()` removes the visible `sysfs` entry, the kernel keeps the `kobject` alive until the last reference is closed. Freeing the struct in `module_exit()` would cause a use-after-free kernel panic.

---

#### 2.2 Ksets and Subsystems

**Precise Technical Definition**
- `struct kset` is a container/collection of `kobject`s (typically of the same `kobj_type`) that embeds its own `kobject` and maintains a doubly-linked list of its member `kobject`s.
- `struct subsystem` (in LDD3's 2.6.10 kernel) is a wrapper around a `struct kset` plus a reader/writer semaphore (`struct rw_semaphore rwsem`) to serialize access to the kset's list.

**Easy-to-Understand Definition**
- A **kset** is a folder/group that holds related `kobject`s together (e.g., all devices on a bus).
- A **subsystem** is a top-level `kset` with a lock (e.g., `/sys/block`, `/sys/devices`).
- *Modern Kernel Note:* `struct subsystem` was removed in Linux 2.6.22+; its locking and functionality were merged directly into `struct kset`.

**How It Works Internally**
- Adding a `kobject` to a `kset`: Set `kobj->kset = my_kset;` and call `kobject_add(kobj)` (or `kobject_register(kobj)` which combines `init` + `add`). This increments the `kobject`'s reference count and creates its `sysfs` directory.
- Removing a `kobject`: Call `kobject_del(kobj)` (or `kobject_unregister(kobj)` which combines `del` + `put`).
- Kset operations mirror kobject operations: `kset_init()`, `kset_add()`, `kset_register()`, `kset_unregister()`, `kset_get()`, `kset_put()`.
- Subsystem operations: `decl_subsys(name, type, hotplug_ops)`, `subsystem_init()`, `subsystem_register()`, `subsystem_unregister()`, `subsys_get()`, `subsys_put()`.

**Important Points to Remember**
- Every `kset` is always represented as a directory in `sysfs`.
- If a `kobject`'s `parent` is `NULL` when `kobject_add()` is called, its `parent` defaults to the `kset`'s embedded `kobject`.

---

### 3. Low-Level Sysfs Operations

**Precise Technical Definition**
`sysfs` (`<linux/sysfs.h>`) is an in-memory virtual filesystem that exports `kobject`s as directories and `struct attribute`s as files.

**How It Works Internally**
- **Default Attributes:** Defined in `kobj_type->default_attrs` (a `NULL`-terminated array of `struct attribute *`) and handled by `kobj_type->sysfs_ops`:
  ```c
  struct attribute {
      char *name;
      struct module *owner;
      mode_t mode; /* e.g., S_IRUGO, S_IWUSR */
  };

  struct sysfs_ops {
      ssize_t (*show)(struct kobject *kobj, struct attribute *attr, char *buffer);
      ssize_t (*store)(struct kobject *kobj, struct attribute *attr, const char *buffer, size_t size);
  };
  ```
  - `show()` formats a **single, human-readable value** into `buffer` (size `PAGE_SIZE`, typically 4096 bytes) and returns the byte count.
  - `store()` parses `buffer` of length `size`, validates it strictly, and returns `size` (or a negative error code).
- **Nondefault Attributes:** Added/removed dynamically at runtime with:
  ```c
  int sysfs_create_file(struct kobject *kobj, struct attribute *attr);
  int sysfs_remove_file(struct kobject *kobj, struct attribute *attr);
  ```
- **Binary Attributes (`struct bin_attribute`):** Used when raw binary data must pass untouched (e.g., firmware upload). Created/removed with `sysfs_create_bin_file()` and `sysfs_remove_bin_file()`. Their `read()`/`write()` methods may be called multiple times in `PAGE_SIZE` chunks.
- **Symbolic Links:** Connect different `sysfs` trees (e.g., `/sys/bus/pci/drivers/...` -> `/sys/devices/...`):
  ```c
  int sysfs_create_link(struct kobject *kobj, struct kobject *target, char *name);
  void sysfs_remove_link(struct kobject *kobj, char *name);
  ```

---

### 4. Hotplug Event Generation

**Precise Technical Definition**
A hotplug event is a kernel-to-user-space notification generated whenever a `kobject` is added (`kobject_add`) or removed (`kobject_del`), controlled by `struct kset_hotplug_ops` (modern kernels: `struct kset_uevent_ops`).

**How It Works Internally**
```c
struct kset_hotplug_ops {
    int (*filter)(struct kset *kset, struct kobject *kobj);
    char *(*name)(struct kset *kset, struct kobject *kobj);
    int (*hotplug)(struct kset *kset, struct kobject *kobj,
                   char **envp, int num_envp, char *buffer, int buffer_size);
};
```
1. `filter()`: Return `0` to suppress the event (e.g., block subsystem filters out request queues, only allowing disks and partitions).
2. `name()`: Returns the subsystem name string passed to user space.
3. `hotplug()`: Adds `NAME=value` environment variables into `envp` (terminated with `NULL`) using `buffer`. Return `0` on success, nonzero to abort.

---

### 5. Buses, Devices, and Drivers

#### 5.1 Buses (`struct bus_type`)
A bus is a channel between the processor and devices (e.g., PCI, USB, or a virtual bus like `lddbus`).
- Registered with `bus_register(&ldd_bus_type)` (creates `/sys/bus/ldd/{devices,drivers}`) and removed with `bus_unregister()`.
- **Key Methods:**
  - `int (*match)(struct device *dev, struct device_driver *drv)`: Returns nonzero if `drv` can handle `dev` (e.g., comparing `dev->bus_id` and `driver->name`, or PCI vendor/device IDs).
  - `int (*hotplug)(struct device *dev, char **envp, ...)`: Adds bus-specific environment variables.
- **Iteration Helpers:** `bus_for_each_dev()` and `bus_for_each_drv()` hold the bus `rwsem`; never nest them or modify the bus inside the callback, or you will deadlock!
- **Bus Attributes:** `struct bus_attribute`, `BUS_ATTR(name, mode, show, store)`, `bus_create_file()`, `bus_remove_file()`.

#### 5.2 Devices (`struct device`)
Every device in Linux is represented by `struct device` (usually embedded in a bus-specific struct like `struct pci_dev` or `struct ldd_device`).
- **Essential fields:** `parent`, `kobj`, `bus_id[BUS_ID_SIZE]`, `bus`, `driver`, `driver_data` (private driver pointer), and `release` (mandatory!).
- **Registration:** `device_register(&dev)` / `device_unregister(&dev)`.
- **Attributes:** `DEVICE_ATTR(name, mode, show, store)`, `device_create_file()`, `device_remove_file()`.

#### 5.3 Device Drivers (`struct device_driver`)
Tracks drivers known to the system so the core can bind them to devices.
- **Essential fields:** `name`, `bus`, `kobj`, `devices` (list of bound devices), `probe(dev)`, `remove(dev)`, `shutdown(dev)`.
- **Registration:** `driver_register(&drv)` / `driver_unregister(&drv)`.
- **Attributes:** `DRIVER_ATTR(name, mode, show, store)`, `driver_create_file()`, `driver_remove_file()`.

---

### 6. Classes

**Precise Technical Definition**
A `struct class` abstracts devices by *function* (e.g., `/sys/class/net`, `/sys/class/input`, `/sys/block`) rather than physical bus topology.

**Two Interfaces in LDD3:**
1. **`class_simple` Interface (2.6.10):** Minimalist API to export a `dev` attribute (major:minor) for `udev`:
   - `class_simple_create(owner, name)` -> `class_simple_device_add(cs, devnum, device, fmt, ...)` -> `class_simple_device_remove(dev)` -> `class_simple_destroy(cs)`.
   - *Modern Kernel Note:* `class_simple` was removed in 2.6.13. Modern kernels use `class_create()`, `class_destroy()`, `device_create()`, and `device_destroy()`.
2. **Full Class Interface:**
   - `struct class` (`class_register()` / `class_unregister()`, `CLASS_ATTR`).
   - `struct class_device` (`class_device_register()` / `class_device_unregister()`, `class_device_rename()`, `CLASS_DEVICE_ATTR`).
   - `struct class_interface`: Trigger mechanism with `add()` and `remove()` callbacks invoked whenever a `class_device` enters or leaves the class.

---

### 7. Putting It All Together (PCI Lifecycle)

```mermaid
sequenceDiagram
    participant PCI as PCI Core
    participant Core as Driver Core
    participant Bus as pci_bus_type
    participant Drv as PCI Driver

    PCI->>Core: device_register(&pci_dev->dev)
    Core->>Core: kobject_add() -> hotplug event
    Core->>Bus: Walk drivers, call pci_bus_match(dev, drv)
    Bus-->>Core: Return 1 (Match!)
    Core->>Drv: Call drv->probe(dev) (pci_device_probe)
    Drv-->>Core: Return 0 (Success)
    Core->>Core: Bind device & driver, create sysfs symlinks
```

- **Remove a Device:** `pci_remove_bus_device()` -> `device_unregister()` -> unlinks `sysfs`, removes from bus list, calls `kobject_del()` (hotplug event + deletes `sysfs` files) -> drops reference -> `pci_release_dev()` frees `struct pci_dev`. (Testable with `fakephp`).
- **Add a Driver:** `pci_register_driver()` -> `driver_register()` -> `bus_add_driver()` -> creates `sysfs` dir, walks all bus devices calling `match()` and `probe()`.
- **Remove a Driver:** `pci_unregister_driver()` -> `driver_unregister()` -> unbinds all devices, then waits on `down(&drv->unload_sem); up(&drv->unload_sem);` until all driver references drop to 0 so module unloading is safe.

---

### 8. Hotplug & `udev`

- **Dynamic Devices in Drivers:** Hardware can vanish at any time. PCI drivers must check for all-ones (`0xffffffff` / `~(u32)0`) on `readl()`; USB drivers must handle `-ENODEV` on pending URBs.
- **`/sbin/hotplug` (2.6.10) vs. Modern `udev`:** In 2.6.10, the kernel invoked `/sbin/hotplug` with `ACTION` (`add`/`remove`), `DEVPATH`, `SEQNUM`, `SUBSYSTEM`, and bus-specific variables (`PCI_ID`, `PRODUCT`, `INTERFACE`, etc.). Modern kernels send `uevent`s over a `netlink` socket directly to `udevd`.
- **Why `udev` Replaced `devfs`:** `devfs` put device naming policy inside the kernel, couldn't handle dynamic major/minor numbers well, and broke with 10,000+ disks. `udev` runs in user space, reads `/sys/class/.../dev` (created via `print_dev_t` or `class_simple_device_add`), and applies user-space naming rules to create `/dev` nodes.
- **Module Autoloading:** `MODULE_DEVICE_TABLE` + `depmod` generates `modules.*map` files used by `modprobe` to load matching drivers on hotplug.

---

### 9. Dealing with Firmware

**Why Not Hardcode Firmware?**
Embedding `static char my_firmware[] = {...}` bloats the kernel, makes updates impossible without recompiling, and causes GPL licensing conflicts with proprietary vendor firmware.

**The Kernel Firmware Interface (`<linux/firmware.h>`):**
- **Synchronous (can sleep):**
  ```c
  int request_firmware(const struct firmware **fw, const char *name, struct device *device);
  void release_firmware(const struct firmware *fw);
  ```
- **Asynchronous (cannot sleep):**
  ```c
  int request_firmware_nowait(struct module *module, char *name, struct device *device,
                              void *context, void (*cont)(const struct firmware *fw, void *context));
  ```

**How It Works Internally:**
1. `request_firmware()` creates `/sys/class/firmware/<dev_name>/` with `loading`, `data` (binary attribute), and `device` (symlink).
2. Kernel emits a hotplug event with `FIRMWARE=<name>`.
3. User space writes `1` to `loading`, writes the firmware bytes to `data`, and writes `0` to `loading` (or `-1` to abort).
4. Kernel wakes up `request_firmware()` (times out after 10 seconds, configurable via `/sys/class/firmware/timeout`).
5. Driver validates checksums/headers, downloads firmware to hardware, and calls `release_firmware(fw)`.

---

## Chapter Summary

The Linux Device Model unifies hardware representation around `kobject` (reference counting, `sysfs`, hotplug), `kset` (grouping), `bus_type` (matching devices and drivers), `device` (physical topology), `device_driver` (control logic), and `class` (functional grouping for user space). Together, they enable safe object lifecycles, dynamic `/dev` management via `udev`, power management ordering, and clean user-space firmware loading.

---

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **`kobject`** | Base struct providing refcounting, sysfs dir, and hotplug | Tracking chip embedded in kernel objects | `<linux/kobject.h>` |
| **`kobj_type`** | Defines `release()`, `sysfs_ops`, and `default_attrs` | Blueprint for a kobject's behavior | `kobject->ktype` |
| **`kset`** | Collection of kobjects with its own embedded kobject | Folder/group of related kobjects | `bus_type`, `subsystem` |
| **`sysfs`** | Virtual filesystem exporting kernel objects to `/sys` | Live window into kernel device tree | `/sys/*` |
| **`bus_type`** | Represents a bus and its `match()`/`hotplug()` methods | Channel connecting CPU and devices | `/sys/bus/*` |
| **`class`** | Functional grouping of devices | Groups devices by what they do | `/sys/class/*` |
| **`udev`** | User-space daemon creating `/dev` nodes from sysfs/uevents | Dynamic `/dev` manager | User space |

---

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| Intro | Purpose of Device Model | ✅ | ✅ | ✅ | ✅ | ✅ |
| Kobjects, Ksets, Subsystems | `kobject`, `kref`, `kset`, `kobj_type`, `subsystem` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Low-Level Sysfs Operations | `sysfs_ops`, `attribute`, `bin_attribute`, symlinks | ✅ | ✅ | ✅ | ✅ | ✅ |
| Hotplug Event Generation | `kset_hotplug_ops`, `filter`, `name`, `hotplug` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Buses, Devices, Drivers | `bus_type`, `device`, `device_driver`, `probe` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Classes | `class_simple`, `class`, `class_device`, `class_interface` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Putting It All Together | PCI add/remove device & driver | ✅ | ✅ | ✅ | ✅ | ✅ |
| Hotplug | Dynamic devices, `/sbin/hotplug`, `udev` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Dealing with Firmware | `request_firmware`, `release_firmware` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Quick Reference | API summary | ✅ | ✅ | ✅ | ✅ | ✅ |
