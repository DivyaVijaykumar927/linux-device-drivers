# Chapter 3 Practice Exercises — Char Drivers

## Conceptual Questions
1. Explain why `dev_t` should never be manipulated with bit-shift operators directly, and name the three macros used instead.
2. In `struct file_operations`, what happens if `.read` is left `NULL`? What happens if `.open` is left `NULL`?
3. Why does `scull_open()` truncate the device (`scull_trim(dev)`) only when `(filp->f_flags & O_ACCMODE) == O_WRONLY`?

## Code-Based Questions
4. Write the C code to dynamically allocate 4 contiguous char device numbers starting at minor `0` with the name `"mychar"`, extract the assigned major number, and handle errors.
5. Given `struct my_dev { int id; struct cdev cdev; };`, write the `open()` function that retrieves `struct my_dev *` from `inode->i_cdev` and stores it in `filp->private_data`.

## Debugging Exercises
6. **Buggy `read()`:**
   ```c
   ssize_t my_read(struct file *filp, char __user *buf, size_t count, loff_t *f_pos) {
       memcpy(buf, kernel_buf, count);
       return count;
   }
   ```
   Identify **two** critical bugs in this function.

## Practical Linux Exercises
7. Run `ls -l /dev/null /dev/zero /dev/tty1` on your Linux machine and identify the major and minor numbers.
8. Run `cat /proc/devices` and list 3 character devices and their major numbers.

## Scenario-Based Questions
9. You are writing a driver for a hardware device that has 2 independent channels (channel 0 and channel 1). How would you use major/minor numbers and `cdev_add()` to expose `/dev/mydev0` and `/dev/mydev1`?

---

## Solutions and Explanations
1. `dev_t` internal bit layout (currently 12-bit major, 20-bit minor) can change in future kernels. Use `MAJOR(dev)`, `MINOR(dev)`, and `MKDEV(major, minor)` from `<linux/kdev_t.h>`.
2. If `.read` is `NULL`, `read()` returns `-EINVAL`. If `.open` is `NULL`, `open()` always succeeds without notifying the driver.
3. To mimic regular file behavior: opening a file for writing (`O_WRONLY`) overwrites/truncates existing data, whereas opening for reading (`O_RDONLY`) preserves it.
4.
   ```c
   dev_t dev;
   int major, err;
   err = alloc_chrdev_region(&dev, 0, 4, "mychar");
   if (err < 0)
       return err;
   major = MAJOR(dev);
   ```
5.
   ```c
   int my_open(struct inode *inode, struct file *filp)
   {
       struct my_dev *dev = container_of(inode->i_cdev, struct my_dev, cdev);
       filp->private_data = dev;
       return 0;
   }
   ```
6. (1) `memcpy()` directly dereferences the `__user` pointer `buf` instead of using `copy_to_user()`, risking a kernel Oops or security hole. (2) It does not update `*f_pos += count` or check `copy_to_user()`'s return value for `-EFAULT`.
7. `/dev/null` -> `1, 3`; `/dev/zero` -> `1, 5`; `/dev/tty1` -> `4, 1`.
8. Example: `1 mem`, `4 tty`, `10 misc`.
9. Allocate 2 minor numbers (`count = 2`) with `alloc_chrdev_region(&dev, 0, 2, "mydev")`. Embed `struct cdev` in `struct my_dev my_devices[2]`, call `cdev_init` and `cdev_add(&my_devices[i].cdev, MKDEV(major, i), 1)` for `i = 0, 1`, and create `/dev/mydev0` (minor 0) and `/dev/mydev1` (minor 1).
