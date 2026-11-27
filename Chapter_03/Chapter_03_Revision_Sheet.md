# Chapter 3 Quick Revision Sheet — Char Drivers

## Key Definitions (one-liners)
- **Char Driver:** A driver for devices accessed as a stream of bytes via `/dev` special files (`c` in `ls -l`).
- **`dev_t`:** 32-bit kernel type holding 12-bit major (driver ID) and 20-bit minor (device instance ID).
- **`struct file_operations`:** Table of function pointers mapping VFS syscalls (`open`, `read`, `write`, `release`) to driver methods.
- **`struct file` (`filp`):** Kernel representation of an open file descriptor (holds `f_pos`, `f_flags`, `f_op`, `private_data`).
- **`struct inode`:** Kernel representation of a file/device node on disk (holds `i_rdev`, `i_cdev`).
- **`struct cdev`:** Kernel's internal structure representing a registered char device.
- **`__user`:** Annotation marking a user-space pointer that must not be directly dereferenced.

## Important APIs
- `MAJOR(dev_t dev)` / `MINOR(dev_t dev)` / `MKDEV(int major, int minor)` — `<linux/kdev_t.h>`
- `int register_chrdev_region(dev_t first, unsigned int count, char *name)` — Static major/minor allocation (`0` on success, `< 0` on error).
- `int alloc_chrdev_region(dev_t *dev, unsigned int firstminor, unsigned int count, char *name)` — Dynamic major allocation (`0` on success).
- `void unregister_chrdev_region(dev_t first, unsigned int count)` — Free device numbers.
- `void cdev_init(struct cdev *cdev, struct file_operations *fops)` — Initialize embedded `cdev`.
- `int cdev_add(struct cdev *dev, dev_t num, unsigned int count)` — Register `cdev` (device becomes **live** immediately).
- `void cdev_del(struct cdev *dev)` — Unregister `cdev`.
- `container_of(ptr, type, member)` — `<linux/kernel.h>` — Get enclosing struct pointer from member pointer.
- `unsigned long copy_to_user(void __user *to, const void *from, unsigned long count)` — Returns bytes **not** copied (`0` = success).
- `unsigned long copy_from_user(void *to, const void __user *from, unsigned long count)` — Returns bytes **not** copied (`0` = success).

## Important Data Structures
- `struct file_operations`: `.owner = THIS_MODULE`, `.llseek`, `.read`, `.write`, `.ioctl`, `.open`, `.release`.
- `struct scull_dev`: `data` (`struct scull_qset *`), `quantum` (4000), `qset` (1000), `size`, `sem`, `cdev`.
- `struct scull_qset`: `void **data`, `struct scull_qset *next`.

## Important Commands/Tools
- `mknod /dev/scull0 c <major> <minor>` — Create char device node.
- `cat /proc/devices` — View registered major numbers.
- `strace <cmd>` — Trace system calls (`open`, `read`, `write`, `close`).

## Important Workflows
**Char Driver Init:**
1. Allocate `dev_t` (`alloc_chrdev_region`).
2. Initialize device structs (`scull_dev`).
3. `cdev_init(&dev->cdev, &scull_fops)` + `dev->cdev.owner = THIS_MODULE`.
4. `cdev_add(&dev->cdev, devno, 1)` (only when ready!).

**Char Driver Cleanup:**
1. `cdev_del(&dev->cdev)`.
2. Free device memory (`scull_trim`).
3. `unregister_chrdev_region(devno, count)`.

## Chapter at a Glance
```mermaid
flowchart LR
    U["User Space: open/read/write"] -->|"syscall"| VFS["VFS"]
    VFS -->|"dev_t -> cdev"| FOPS["file_operations"]
    FOPS -->|"open"| OPEN["container_of -> private_data"]
    FOPS -->|"read/write"| COPY["copy_to_user / copy_from_user"]
```
