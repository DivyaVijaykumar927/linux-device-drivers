# Chapter 14 Quick Revision Sheet — The Linux Device Model

## Key Definitions (One-Liners)
- **`struct kobject`:** Base struct providing reference counting, `sysfs` representation, hierarchy linking, and hotplug events.
- **`struct kobj_type`:** Defines `release()`, `sysfs_ops`, and `default_attrs` for a class of `kobject`s.
- **`struct kset`:** Container of `kobject`s with its own embedded `kobject` and child list.
- **`struct bus_type`:** Represents a bus; matches `device`s and `device_driver`s via `match()`.
- **`struct device`:** Represents a physical or virtual device in `/sys/devices`.
- **`struct device_driver`:** Represents a driver with `probe()`, `remove()`, and `shutdown()` callbacks.
- **`struct class`:** Functional grouping of devices in `/sys/class` (e.g., `net`, `tty`, `input`).
- **`udev`:** User-space daemon that creates `/dev` nodes dynamically using `sysfs` and hotplug `uevent`s.

---

## Important APIs

| API | Purpose | Return Value |
|---|---|---|
| `void kobject_init(struct kobject *kobj)` | Initialize kobject, set refcount to 1 | `void` |
| `int kobject_set_name(struct kobject *kobj, const char *fmt, ...)` | Set kobject's sysfs name | `0` or `-ENOMEM` |
| `struct kobject *kobject_get(struct kobject *kobj)` | Increment refcount | `kobj` or `NULL` |
| `void kobject_put(struct kobject *kobj)` | Decrement refcount; calls `release()` at 0 | `void` |
| `int kobject_add(struct kobject *kobj)` | Add kobject to kset/sysfs, emit hotplug | `0` or negative err |
| `void kobject_del(struct kobject *kobj)` | Remove from sysfs/kset, emit hotplug | `void` |
| `int sysfs_create_file(struct kobject *kobj, struct attribute *attr)` | Add nondefault sysfs attribute | `0` or negative err |
| `int sysfs_create_link(struct kobject *kobj, struct kobject *target, char *name)` | Create relative sysfs symlink | `0` or negative err |
| `int bus_register(struct bus_type *bus)` | Register bus under `/sys/bus` | `0` or negative err |
| `int device_register(struct device *dev)` | Register device, trigger `match`/`probe` | `0` or negative err |
| `int driver_register(struct device_driver *drv)` | Register driver, trigger `match`/`probe` | `0` or negative err |
| `int request_firmware(const struct firmware **fw, char *name, struct device *dev)` | Synchronously load firmware (sleeps) | `0` or negative err |
| `void release_firmware(const struct firmware *fw)` | Free firmware buffer | `void` |

---

## Important Data Structures
- **`struct kobj_type`:** `release`, `sysfs_ops`, `default_attrs`.
- **`struct sysfs_ops`:** `show(kobj, attr, buf)`, `store(kobj, attr, buf, size)`.
- **`struct bin_attribute`:** `attr`, `size`, `read()`, `write()` (for raw binary data like firmware).
- **`struct bus_type`:** `name`, `drivers` (kset), `devices` (kset), `match()`, `hotplug()`.
- **`struct device`:** `parent`, `kobj`, `bus_id`, `bus`, `driver`, `driver_data`, `release()`.
- **`struct device_driver`:** `name`, `bus`, `kobj`, `devices`, `probe()`, `remove()`, `shutdown()`.

---

## Important Workflows

### Device-Driver Binding Flow
1. `device_register()` (or `driver_register()`) adds object to bus list.
2. Driver core walks opposite list calling `bus->match(dev, drv)`.
3. If `match()` returns nonzero, core sets `dev->driver = drv` and calls `drv->probe(dev)`.
4. If `probe()` returns `0`, binding succeeds and `sysfs` symlinks are created.

### Firmware Loading Flow
1. Driver calls `request_firmware(&fw, "fw.bin", dev)`.
2. Kernel creates `/sys/class/firmware/<dev>/{loading,data,device}` and emits hotplug event (`FIRMWARE=fw.bin`).
3. User space writes `1` -> `loading`, binary -> `data`, `0` -> `loading`.
4. Driver validates `fw->data` (`fw->size`), uploads to hardware, calls `release_firmware(fw)`.

---

## Chapter at a Glance

```mermaid
flowchart LR
    Kobj["kobject (refcount, sysfs, uevent)"] --> Kset["kset (grouping)"]
    Kobj --> Bus["bus_type (match)"]
    Kobj --> Dev["device (parent, release)"]
    Kobj --> Drv["device_driver (probe, remove)"]
    Kobj --> Cls["class (functional /sys/class)"]
    Bus -->|matches| Dev
    Bus -->|matches| Drv
    Cls -->|exports dev| Udev["udev (/dev nodes)"]
```
