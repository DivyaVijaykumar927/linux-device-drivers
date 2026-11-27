# Chapter 3 Interview Preparation — Char Drivers

## Beginner Questions (with detailed answers)

1. **What is the difference between a major number and a minor number in Linux?**
   - **Answer:** The **major number** identifies the driver associated with the device (e.g., major 1 is the `mem` driver for `/dev/null` and `/dev/zero`). The **minor number** is used by the driver itself to distinguish between specific device instances or modes (e.g., minor 3 vs. minor 5). In `dev_t` (32-bit), 12 bits are used for major and 20 bits for minor, accessed via `MAJOR(dev)`, `MINOR(dev)`, and `MKDEV(major, minor)`.

2. **What is the difference between `struct file` and `struct inode`?**
   - **Answer:** `struct inode` represents the **file on disk** (or device node) and is unique per file; it holds `i_rdev` and `i_cdev`. `struct file` represents an **open file descriptor** in kernel space; each `open()` creates a new `struct file` pointing to the same `struct inode`, and holds `f_pos`, `f_flags`, `f_op`, and `private_data`.

3. **Why can't kernel code directly dereference a user-space pointer (`__user`)?**
   - **Answer:** (1) User-space virtual addresses may not be mapped in kernel mode. (2) User-space memory is swappable; if a page is swapped out, dereferencing it in kernel mode causes an illegal page fault (kernel Oops). (3) A malicious user could pass a kernel address to read/overwrite arbitrary kernel memory. Always use `copy_to_user()` and `copy_from_user()`.

---

## Intermediate Questions (with detailed answers)

4. **How does `container_of()` work, and why is it used in `open()`?**
   - **Answer:** `container_of(ptr, type, member)` takes a pointer to a struct member (`inode->i_cdev`) and returns a pointer to the enclosing structure (`struct scull_dev`) by subtracting `offsetof(type, member)` from `ptr`. In `open()`, the kernel only passes `struct inode *` and `struct file *`, so `container_of(inode->i_cdev, struct scull_dev, cdev)` lets the driver retrieve its custom device struct and save it in `filp->private_data`.

5. **What is the difference between `flush()` and `release()` in `file_operations`?**
   - **Answer:** `flush()` is called **every time** a process calls `close()` on a file descriptor (including copies created by `fork()` or `dup()`). `release()` is called **only once**, when the reference count on `struct file` drops to `0` (i.e., when the last copy is closed).

6. **What do `copy_to_user()` and `copy_from_user()` return, and can they sleep?**
   - **Answer:** They return the number of bytes **not** copied (`0` means complete success). If non-zero, the driver should return `-EFAULT`. Yes, they **can sleep** because if the user-space page is swapped out, the virtual memory subsystem may put the process to sleep while fetching the page from disk. Therefore, they must not be called from atomic/interrupt context or while holding a spinlock.

---

## Advanced Questions (with detailed answers)

7. **Why must you not call `cdev_add()` until your driver is completely initialized?**
   - **Answer:** As soon as `cdev_add()` returns, the device is **live** in the kernel. User-space processes (or `udev`) can immediately open the device and invoke `file_operations` methods. If internal structures (like semaphores, memory, or hardware) aren't initialized yet, race conditions or crashes will occur.

8. **Why does `scull_read()` and `scull_write()` transfer only one quantum per call?**
   - **Answer:** The POSIX/Linux `read()` and `write()` semantics allow a driver to return fewer bytes than requested (a **partial transfer**). By handling at most one quantum (4000 bytes) per call, `scull` avoids complex looping inside the kernel. User-space libraries like `fread()`/`fwrite()` automatically loop and reissue the syscall until all requested bytes are transferred.

---

## Scenario-Based Questions (with detailed answers)

9. **Scenario:** You load your char driver with `alloc_chrdev_region()`, and `insmod` succeeds, but `cat /dev/mydev` says `No such file or directory`. Why?
   - **Answer:** `alloc_chrdev_region()` only reserves the `dev_t` numbers in the kernel, and `cdev_add()` only registers the `cdev` internally. Neither creates the `/dev/mydev` device node. You must create it using `mknod /dev/mydev c <major> <minor>` (reading `<major>` from `/proc/devices`) or via `udev`/`device_create()`.

10. **Scenario:** Process A opens `/dev/scull0`, forks Process B, and Process A calls `close()`. Will `scull_release()` be called?
    - **Answer:** No. `fork()` increments the reference count on `struct file`. When Process A calls `close()`, the count drops from 2 to 1. `scull_release()` will only be called when Process B also closes its descriptor (or exits), dropping the count to 0.

---

## Common Misconceptions to Avoid
- **Misconception:** `register_chrdev_region()` registers `file_operations`. **Fact:** It only reserves `dev_t` numbers; `cdev_add()` registers `file_operations`.
- **Misconception:** `struct file` is the same as `FILE *` in C. **Fact:** `FILE *` is a `glibc` user-space struct; `struct file` is a kernel-space VFS struct.
- **Misconception:** `copy_to_user()` returns the number of bytes copied. **Fact:** It returns the number of bytes **NOT** copied (`0` = success).

## Key Points Interviewers Test
- `alloc_chrdev_region()` vs `register_chrdev_region()` vs legacy `register_chrdev()`.
- `cdev_init()` + `cdev_add()` lifecycle and when the device becomes live.
- `container_of()` + `filp->private_data` pattern in `open()`.
- `copy_to_user()`/`copy_from_user()` return value, `-EFAULT`, and sleeping behavior.
