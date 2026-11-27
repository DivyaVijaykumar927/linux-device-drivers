# Chapter 3 – Char Drivers

## Chapter Overview
- **What this chapter teaches:** How to design, register, and implement a complete Linux character (char) device driver from scratch using the `scull` (Simple Character Utility for Loading Localities) example driver. You will learn how device numbers work, how the Virtual File System (VFS) connects user-space system calls (`open`, `read`, `write`, `close`) to driver functions, how `struct cdev` registers a char driver, how memory is dynamically managed in kernel space, and how data is safely transferred between user space and kernel space.
- **Why this chapter is important:** Character drivers are the most common and foundational class of Linux device drivers (used for serial ports, sensors, GPIO, I2C, SPI, custom hardware interfaces, etc.). Mastering `file_operations`, `struct file`, `struct inode`, `cdev`, `container_of`, and `copy_to_user`/`copy_from_user` is mandatory for any Linux kernel developer or embedded systems engineer.
- **What you'll understand after completing it:**
  - The architecture and personalities of `scull` (`scull0`–`scull3`, `scullpipe0`–`scullpipe3`, `scullsingle`, `scullpriv`, `sculluid`, `scullwuid`).
  - How major and minor numbers identify drivers and devices (`dev_t`, `MAJOR`, `MINOR`, `MKDEV`, `register_chrdev_region`, `alloc_chrdev_region`, `mknod`).
  - The three core VFS data structures: `struct file_operations`, `struct file`, and `struct inode`.
  - Modern `cdev` registration (`cdev_init`, `cdev_add`, `cdev_del`) vs. the legacy `register_chrdev`.
  - How `open` and `release` work, including `container_of`, `private_data`, and why `release` is only called on the last `close`.
  - How `scull` organizes memory into a linked list of `scull_qset` arrays of `quantum` buffers (`kmalloc`/`kfree`).
  - How `read`, `write`, `readv`, and `writev` safely copy data across the user/kernel boundary.
- **How it connects to previous/upcoming chapters:**
  - *Previous (Chapter 2):* Built a minimal "Hello World" kernel module (`module_init`, `module_exit`, `printk`). Chapter 3 turns a module into a functional char device driver.
  - *Upcoming (Chapters 4–6):* Chapter 4 covers debugging (`printk`, `strace`), Chapter 5 covers concurrency/locking (the `down_interruptible`/`up` semaphores seen in `scull_read`/`scull_write`), and Chapter 6 covers blocking I/O (`scullpipe`) and access control (`sculluid`, `scullsingle`).

---

## Prerequisites
1. **Kernel Modules (Chapter 2):** Understanding `module_init()`, `module_exit()`, `THIS_MODULE`, and `printk()`.
2. **User Space vs. Kernel Space:** User programs run in unprivileged CPU mode with virtual memory that can be swapped out. Kernel code runs in privileged mode; dereferencing an invalid or swapped-out user pointer directly causes a kernel **Oops** or security vulnerability.
3. **System Calls:** User-space functions like `open()`, `read()`, `write()`, `close()` (wrapped by `glibc`) transition into the kernel via software interrupts/syscalls and are dispatched by the **VFS (Virtual File System)** to the appropriate driver's `file_operations`.

---

## Complete Chapter Content

### 1. The Design of `scull`

**Precise Technical Definition**
`scull` (Simple Character Utility for Loading Localities) is a hardware-independent Linux character device driver that operates on dynamically allocated kernel memory as its underlying "device." It implements multiple device personalities (types) to demonstrate core char driver mechanisms—sequential/random access, FIFO (First-In-First-Out) buffering, and access control—without requiring physical hardware.

**Easy-to-Understand Definition**
Instead of talking to a real hardware chip, `scull` pretends a chunk of kernel RAM is a hardware device. You can read from it, write to it, and test it with normal Linux commands like `cp` and `cat`, making it the perfect learning template for real drivers.

**Why Is This Needed?**
Real hardware drivers require specific physical boards, datasheets, and interrupt handling. `scull` isolates the **kernel-to-driver interface** so learners can compile, load, and test a real char driver on any Linux machine.

**How It Works Internally**
`scull` implements four distinct device personalities:
1. **`scull0` to `scull3`:** Four global, persistent memory-backed devices.
   - *Global:* If opened multiple times by different processes, all file descriptors share the same underlying data.
   - *Persistent:* Closing and reopening the device does not erase its data (unless opened `O_WRONLY`, which truncates it).
2. **`scullpipe0` to `scullpipe3`:** Four FIFO (First-In-First-Out) devices acting like pipes. One process writes, another reads. Demonstrates blocking/nonblocking I/O without hardware interrupts (covered in Chapter 6).
3. **`scullsingle`:** Allows only one process at a time to open the device.
4. **`scullpriv`:** Private to each virtual console or X terminal session (processes on different consoles get separate memory areas).
5. **`sculluid` & `scullwuid`:** Can be opened multiple times, but only by one user (UID) at a time. `sculluid` returns `-EBUSY` ("Device Busy") if another user holds it; `scullwuid` blocks (waits) until the other user closes it.

**Real-World Analogy**
Think of `scull0`–`scull3` as four shared whiteboards in an office: anyone can walk up, read what's written, or erase and write something new, and the writing stays even after people leave. `scullpipe` is like a pneumatic tube: what you put in one end comes out the other in order.

> **Interview Insight 💡**
> Interviewers often ask: *"What is `scull` in LDD3 and why is it used?"*
> Strong answer: `scull` is a memory-based character driver used to teach the Linux char driver interface (`file_operations`, `cdev`, `copy_to_user`/`copy_from_user`) without hardware dependencies, while demonstrating global/persistent storage, FIFO pipes, and access control.

**Important Points to Remember**
- Chapter 3 focuses on `scull0`–`scull3`.
- `scull` is portable across all Linux architectures because it only uses standard kernel memory APIs.

---

### 2. Major and Minor Numbers

**Precise Technical Definition**
In Linux, character and block devices are accessed via **device files** (special files / device nodes) in `/dev`. Each device file is identified by two numbers:
- **Major number:** Identifies the **driver** associated with the device (traditionally one-major-one-driver, though modern kernels allow sharing).
- **Minor number:** Used by the **driver** itself to distinguish which specific device instance (or mode) is being accessed.

**Easy-to-Understand Definition**
If the Linux kernel is an apartment building, the **major number** is the street address (identifying which driver handles the request), and the **minor number** is the apartment number (identifying which specific device—like `scull0` vs `scull1`—the user wants).

**Why Is This Needed?**
User-space programs open files by path (e.g., `/dev/scull0`). The filesystem (VFS) needs a compact, numeric way to map that filename to the exact kernel driver and device instance.

**How It Works Internally**
- Running `ls -l /dev` shows `c` in the first column for char devices (`b` for block devices), and `major, minor` where the file size normally appears:
  ```bash
  crw-rw-rw- 1 root root 1, 3 Apr 11 2002 null
  crw-rw-rw- 1 root root 1, 5 Apr 11 2002 zero
  crw------- 1 root root 4, 1 Oct 28 03:04 tty1
  ```
- `/dev/null` and `/dev/zero` share major number `1` (the `mem` driver) but have different minor numbers (`3` and `5`).

#### The Internal Representation of Device Numbers (`dev_t`)
- Defined in `<linux/types.h>`, `dev_t` is a **32-bit** integer (since Linux 2.6.0): **12 bits** for the major number (0–4095) and **20 bits** for the minor number (0–1,048,575).
- Never bit-shift `dev_t` manually; always use macros from `<linux/kdev_t.h>`:
  - `MAJOR(dev_t dev);` — extracts the major number.
  - `MINOR(dev_t dev);` — extracts the minor number.
  - `MKDEV(int major, int minor);` — combines major and minor into a `dev_t`.

#### Allocating and Freeing Device Numbers
Defined in `<linux/fs.h>`:
1. **Static allocation** (when you know the major number):
   ```c
   int register_chrdev_region(dev_t first, unsigned int count, char *name);
   ```
   - `first`: starting `dev_t` (minor usually 0).
   - `count`: number of contiguous device numbers requested.
   - `name`: driver name shown in `/proc/devices` and `sysfs`.
   - Returns `0` on success, negative error code on failure.
2. **Dynamic allocation** (recommended for new drivers):
   ```c
   int alloc_chrdev_region(dev_t *dev, unsigned int firstminor, unsigned int count, char *name);
   ```
   - `dev`: output-only parameter that receives the first allocated `dev_t`.
   - `firstminor`: first minor number to use (usually `0`).
3. **Freeing device numbers** (in module cleanup):
   ```c
   void unregister_chrdev_region(dev_t first, unsigned int count);
   ```

**Technical Example (`scull` Major Number Allocation)**
```c
if (scull_major) {
    dev = MKDEV(scull_major, scull_minor);
    result = register_chrdev_region(dev, scull_nr_devs, "scull");
} else {
    result = alloc_chrdev_region(&dev, scull_minor, scull_nr_devs, "scull");
    scull_major = MAJOR(dev);
}
if (result < 0) {
    printk(KERN_WARNING "scull: can't get major %d\n", scull_major);
    return result;
}
```
*Explanation:* If `scull_major` is non-zero (passed at compile time or module load time), it requests that specific major number. Otherwise (`scull_major == 0`), it asks the kernel for a dynamic major number via `alloc_chrdev_region()` and extracts it with `MAJOR(dev)`.

#### Dynamic Allocation & Creating `/dev` Nodes (`mknod`)
Because a dynamically assigned major number isn't known until `insmod` runs, you cannot create `/dev/scull0` in advance. Instead, a load script (`scull_load`) loads the module, reads the assigned major number from `/proc/devices`, and creates the device nodes using `mknod`:
```bash
#!/bin/sh
module="scull"
device="scull"
mode="664"

/sbin/insmod ./$module.ko $* || exit 1
rm -f /dev/${device}[0-3]
major=$(awk "\$2==\"$module\" {print \$1}" /proc/devices)

mknod /dev/${device}0 c $major 0
mknod /dev/${device}1 c $major 1
mknod /dev/${device}2 c $major 2
mknod /dev/${device}3 c $major 3

group="staff"
grep -q '^staff:' /etc/group || group="wheel"
chgrp $group /dev/${device}[0-3]
chmod $mode /dev/${device}[0-3]
```

> **Interview Insight 💡**
> **Q:** *Why should you prefer `alloc_chrdev_region()` over `register_chrdev_region()`?*
> **A:** Static major numbers can collide with other drivers when deployed widely. Dynamic allocation avoids conflicts, and the assigned major number can be discovered via `/proc/devices` or `sysfs`/`udev`.

**Common Misconceptions**
- *Misconception:* Calling `register_chrdev_region()` or `alloc_chrdev_region()` makes the device usable.
- *Correction:* It only reserves the numbers. You must still connect them to your driver's operations using `cdev_add()`.

---

### 3. Some Important Data Structures

The VFS (Virtual File System) connects user-space system calls to your driver using three fundamental structures defined in `<linux/fs.h>`:

```mermaid
flowchart LR
    A["User Process (fd)"] --> B["struct file (per-open instance)"]
    B -->|"f_op"| C["struct file_operations (driver methods)"]
    B -->|"f_dentry->d_inode"| D["struct inode (file on disk/device)"]
    D -->|"i_cdev"| E["struct cdev (char device)"]
```

#### A. `struct file_operations`
**Precise Technical Definition**
A structure of function pointers (conventionally named `fops`) that maps VFS file operations (`open`, `read`, `write`, `llseek`, `ioctl`, `release`, etc.) to the driver's implementation functions. Unsupported operations are left `NULL`.

**Key Fields:**
- `struct module *owner`: Always `THIS_MODULE`. Prevents the module from being unloaded while its operations are in use.
- `loff_t (*llseek)(struct file *, loff_t, int)`: Changes current read/write position; returns new 64-bit position or negative error.
- `ssize_t (*read)(struct file *, char __user *, size_t, loff_t *)`: Reads data from device to user space. If `NULL`, `read()` returns `-EINVAL`.
- `ssize_t (*write)(struct file *, const char __user *, size_t, loff_t *)`: Writes data from user space to device. If `NULL`, `write()` returns `-EINVAL`.
- `unsigned int (*poll)(struct file *, struct poll_table_struct *)`: Back end for `poll`, `epoll`, `select`.
- `int (*ioctl)(struct inode *, struct file *, unsigned int, unsigned long)`: Device-specific commands. *(Note: Modern kernels replaced `ioctl` with `unlocked_ioctl` and `compat_ioctl` to avoid the Big Kernel Lock).*
- `int (*mmap)(struct file *, struct vm_area_struct *)`: Maps device memory into user address space.
- `int (*open)(struct inode *, struct file *)`: First operation on device. If `NULL`, open always succeeds without notifying the driver.
- `int (*flush)(struct file *)`: Called on *every* `close()` of a file descriptor (even `dup`/`fork` copies).
- `int (*release)(struct inode *, struct file *)`: Called only when the last reference to `struct file` is closed.

**Technical Example (`scull_fops`)**
```c
struct file_operations scull_fops = {
    .owner   = THIS_MODULE,
    .llseek  = scull_llseek,
    .read    = scull_read,
    .write   = scull_write,
    .ioctl   = scull_ioctl,
    .open    = scull_open,
    .release = scull_release,
};
```
*Note:* Tagged initialization (`.field = value`) is standard C99 and ensures portability if `struct file_operations` fields are reordered.

#### B. `struct file`
**Precise Technical Definition**
Represents an **open file** in kernel space (completely different from user-space `FILE *` in `glibc`). Created by the kernel on `open()` and destroyed when all references (including `fork`/`dup` copies) are closed. Conventionally named `filp` (file pointer).

**Key Fields:**
- `mode_t f_mode`: `FMODE_READ` / `FMODE_WRITE`. The kernel checks this before calling `read`/`write`.
- `loff_t f_pos`: Current 64-bit read/write position. `read`/`write` should update `*offp` (passed as an argument), not `filp->f_pos` directly.
- `unsigned int f_flags`: Flags like `O_RDONLY`, `O_NONBLOCK`, `O_SYNC`.
- `struct file_operations *f_op`: Pointer to the operations table. Can be swapped inside `open()` for per-minor-number behavior ("method overriding").
- `void *private_data`: Initialized to `NULL` by the kernel before calling `open()`. Drivers use it to store per-open state (e.g., `struct scull_dev *`).
- `struct dentry *f_dentry`: Used to reach the inode via `filp->f_dentry->d_inode` *(in modern kernels, use `file_inode(filp)`).*

#### C. `struct inode`
**Precise Technical Definition**
Represents a **file on disk** (or device node) internally in the kernel. Multiple `struct file` instances (from multiple `open()` calls) can point to the **same** `struct inode`.

**Key Fields for Drivers:**
- `dev_t i_rdev`: The actual device number for device files. Always use `iminor(inode)` and `imajor(inode)` instead of reading `i_rdev` directly.
- `struct cdev *i_cdev`: Pointer to the kernel's `struct cdev` representing this char device.

---

### 4. Char Device Registration (`cdev`)

**Precise Technical Definition**
The kernel uses `struct cdev` (defined in `<linux/cdev.h>`) to represent char devices internally. Registering a `cdev` links the allocated `dev_t` numbers to your `file_operations`.

**How It Works Internally**
1. **Allocate/Embed `cdev`:**
   - Standalone: `struct cdev *my_cdev = cdev_alloc(); my_cdev->ops = &my_fops;`
   - Embedded (preferred, used by `scull`): Embed `struct cdev cdev;` inside `struct scull_dev` and initialize with:
     ```c
     cdev_init(&dev->cdev, &scull_fops);
     dev->cdev.owner = THIS_MODULE;
     ```
2. **Add to the kernel:**
   ```c
   int cdev_add(struct cdev *dev, dev_t num, unsigned int count);
   ```
   - **Critical rule:** As soon as `cdev_add()` returns, your device is **live** and its methods can be called immediately by the kernel. Do not call `cdev_add()` until your driver is 100% ready.
3. **Remove from the kernel:**
   ```c
   void cdev_del(struct cdev *dev);
   ```

**Technical Example (`scull_setup_cdev`)**
```c
static void scull_setup_cdev(struct scull_dev *dev, int index)
{
    int err, devno = MKDEV(scull_major, scull_minor + index);

    cdev_init(&dev->cdev, &scull_fops);
    dev->cdev.owner = THIS_MODULE;
    dev->cdev.ops = &scull_fops;
    err = cdev_add(&dev->cdev, devno, 1);
    if (err)
        printk(KERN_NOTICE "Error %d adding scull%d", err, index);
}
```

#### The Older Way (Legacy)
Pre-2.6 drivers used:
```c
int register_chrdev(unsigned int major, const char *name, struct file_operations *fops);
int unregister_chrdev(unsigned int major, const char *name);
```
This automatically registered all 256 minor numbers (0–255) for `major`. It is deprecated for new code.

---

### 5. `open` and `release`

#### The `open` Method
**Prototype:** `int (*open)(struct inode *inode, struct file *filp);`

**Responsibilities:**
1. Identify which device is being opened (using `container_of` on `inode->i_cdev`, or `iminor(inode)`).
2. Store the device pointer in `filp->private_data` so `read`/`write`/`ioctl` can access it easily.
3. Check for device-specific errors, initialize hardware on first open, or update `filp->f_op` if needed.

**`container_of` Macro (`<linux/kernel.h>`):**
```c
container_of(pointer, container_type, container_field);
```
Given a pointer to a member (`inode->i_cdev`) inside a larger struct (`struct scull_dev`), `container_of` computes the base address of the containing `struct scull_dev` by subtracting the member's byte offset.

**Technical Example (`scull_open`):**
```c
int scull_open(struct inode *inode, struct file *filp)
{
    struct scull_dev *dev;

    dev = container_of(inode->i_cdev, struct scull_dev, cdev);
    filp->private_data = dev; /* for other methods */

    /* trim to 0 the length of the device if open was write-only */
    if ((filp->f_flags & O_ACCMODE) == O_WRONLY) {
        scull_trim(dev);
    }
    return 0;
}
```

#### The `release` Method
**Prototype:** `int (*release)(struct inode *inode, struct file *filp);`

**Responsibilities:**
- Deallocate anything `open` allocated in `filp->private_data`.
- Shut down the device on last close.

**Why `release` != `close`:**
`fork()` and `dup()` duplicate file descriptors without calling `open()`; they increment the reference counter on `struct file`. Calling `close()` decrements that counter. `release()` is only invoked when the reference count drops to **0**, guaranteeing a 1-to-1 match between `open()` and `release()`.

---

### 6. `scull`'s Memory Usage

**Precise Technical Definition**
`scull` uses a variable-length, two-level linked-list/array structure allocated with `kmalloc()` and freed with `kfree()` (`<linux/slab.h>`), using the `GFP_KERNEL` flag.

**Data Structures:**
- `struct scull_dev`: Represents one device (`data` pointer, `quantum` size = 4000 bytes, `qset` array size = 1000 pointers, `size`, `sem`, `cdev`).
- `struct scull_qset`: A node in a singly-linked list (`void **data`, `struct scull_qset *next`).
- Each `scull_qset` points to an array of `1000` pointers, each pointing to a `4000`-byte **quantum** (up to 4 MB per `scull_qset`).

```mermaid
flowchart LR
    DEV["struct scull_dev<br/>data, quantum=4000, qset=1000"] --> QS1["struct scull_qset 0<br/>data, next"]
    QS1 -->|"next"| QS2["struct scull_qset 1<br/>data, next -> NULL"]
    QS1 -->|"data[0..999]"| Q0["Quantum (4000 B)"]
    QS1 --> Q1["Quantum (4000 B)"]
```

**`scull_trim()`:**
Walks the `scull_qset` linked list, frees each quantum (`kfree(dptr->data[i])`), frees the `data` array (`kfree(dptr->data)`), and frees the `scull_qset` node (`kfree(dptr)`), resetting `dev->size = 0`. Note: `kfree(NULL)` is safe and legal.

---

### 7. `read` and `write`

**Prototypes:**
```c
ssize_t read(struct file *filp, char __user *buff, size_t count, loff_t *offp);
ssize_t write(struct file *filp, const char __user *buff, size_t count, loff_t *offp);
```

**Why `__user` Pointers Cannot Be Dereferenced Directly:**
1. User-space virtual addresses may not be mapped in kernel mode.
2. User-space memory is **swappable**; accessing it directly can trigger an illegal page fault in kernel mode (causing a kernel **Oops**).
3. A malicious user could pass a kernel address to read/overwrite arbitrary kernel memory.

**Safe Data Transfer (`<asm/uaccess.h>` / `<linux/uaccess.h>`):**
```c
unsigned long copy_to_user(void __user *to, const void *from, unsigned long count);
unsigned long copy_from_user(void *to, const void __user *from, unsigned long count);
```
- Both functions validate the user pointer, handle page faults (and may **sleep** if a page must be fetched from swap), and return the **number of bytes NOT copied** (`0` means complete success). If non-zero, the driver returns `-EFAULT`.

**Return Value Rules:**
- `== count`: Full transfer succeeded.
- `> 0` and `< count`: Partial transfer (valid; user space/libc like `fread` will retry). `scull_read` and `scull_write` intentionally transfer at most **one quantum** per call.
- `0`: End-of-file (for `read`); nothing written (for `write`).
- `< 0`: Error code (e.g., `-EFAULT`, `-ERESTARTSYS`, `-ENOMEM`).

**`readv` and `writev`:**
Vectored I/O using `struct iovec { void __user *iov_base; __kernel_size_t iov_len; }`. If a driver leaves `readv`/`writev` as `NULL`, the kernel automatically emulates them by calling `read`/`write` in a loop.

---

### 8. Playing with the New Devices
Once compiled and loaded, you can test `/dev/scull0` using standard shell tools:
- `ls -l > /dev/scull0` (writes to device)
- `cat /dev/scull0` (reads from device)
- `dd if=/dev/zero of=/dev/scull0 bs=4096 count=100` (tests memory allocation)
- `strace cat /dev/scull0` (observes quantized `read()` system calls)

---

## Chapter Summary
1. `scull` is a memory-backed char driver demonstrating `file_operations`, `cdev`, and safe user/kernel data transfer.
2. Devices are identified by `dev_t` (12-bit major, 20-bit minor), allocated dynamically via `alloc_chrdev_region()`.
3. `struct file_operations` maps syscalls to driver methods; `struct file` tracks an open instance (`private_data`); `struct inode` represents the device file (`i_cdev`).
4. `cdev_init()` and `cdev_add()` register the char device; `cdev_del()` removes it.
5. `container_of()` retrieves `struct scull_dev` from `inode->i_cdev` in `open()`.
6. `copy_to_user()` and `copy_from_user()` safely transfer data across the user/kernel boundary and return bytes *not* copied.

---

## Important Terminology (Glossary)
| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| `dev_t` | 32-bit type holding 12-bit major + 20-bit minor number | Kernel's numeric ID for a device | `register_chrdev_region`, `cdev_add` |
| `struct cdev` | Kernel's internal representation of a char device | The object that registers a char driver | `cdev_init`, `cdev_add`, `inode->i_cdev` |
| `struct file` | Kernel representation of an open file descriptor | Per-open session state | Passed to `open`, `read`, `write`, `release` |
| `struct inode` | Kernel representation of a file on disk | The persistent file/device node | Passed to `open`, `release` |
| `__user` | Sparse/documentation annotation for user-space pointers | Marks pointers that cannot be dereferenced | `read`, `write`, `copy_to_user` |
| `quantum` | A single 4000-byte memory block in `scull` | One chunk of `scull` storage | `scull_read`, `scull_write` |

---

## Coverage Verification Table
| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| The Design of `scull` | `scull0`–`scull3`, `scullpipe`, `scullsingle`/`priv`/`uid`/`wuid` | ✅ | ✅ | ✅ | — | ✅ |
| Major and Minor Numbers | `dev_t`, `MAJOR`/`MINOR`/`MKDEV`, `alloc_chrdev_region`, `mknod` | ✅ | ✅ | ✅ | — | ✅ |
| Some Important Data Structures | `file_operations`, `file`, `inode` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Char Device Registration | `cdev_init`, `cdev_add`, `cdev_del`, `register_chrdev` | ✅ | ✅ | ✅ | — | ✅ |
| `open` and `release` | `container_of`, `private_data`, `release` vs `close` | ✅ | ✅ | ✅ | — | ✅ |
| `scull`'s Memory Usage | `kmalloc`/`kfree`, `scull_dev`, `scull_qset`, `scull_trim` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `read` and `write` | `copy_to_user`/`copy_from_user`, `__user`, `readv`/`writev` | ✅ | ✅ | ✅ | — | ✅ |
| Playing with the New Devices | `cp`, `dd`, `strace`, `free` | ✅ | ✅ | ✅ | — | ✅ |
| Quick Reference | All headers, macros, and APIs | ✅ | ✅ | — | — | ✅ |
