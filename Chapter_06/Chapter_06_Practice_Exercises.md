# Chapter 6 Practice Exercises — Advanced Char Driver Operations

## Conceptual Questions
1. Explain the 4 fields encoded into a 32-bit `ioctl` command number by `_IOWR(type, nr, datatype)`.
2. Why should a driver return `-ENOTTY` instead of `-EINVAL` for an unrecognized `ioctl` command?
3. What is the difference between `TASK_INTERRUPTIBLE` and `TASK_UNINTERRUPTIBLE`?
4. List the 3 steps user space must perform to receive `SIGIO` asynchronous notifications from a driver.

## Code-Based Questions
5. **Write `ioctl` macros:** Define a magic number `'x'` and three `ioctl` commands:
   - `MYDEV_RESET` (no argument)
   - `MYDEV_SET_MODE` (writes an `int` from user space to driver)
   - `MYDEV_GET_STATUS` (reads a `struct my_status` from driver to user space)
6. **Fix the bug:** What is wrong with this `read` function?
   ```c
   ssize_t my_read(struct file *filp, char __user *buf, size_t count, loff_t *f_pos)
   {
       spin_lock(&dev->lock);
       wait_event_interruptible(dev->inq, dev->data_ready);
       spin_unlock(&dev->lock);
       ...
   }
   ```

## Debugging Exercises
7. A user-space program opens `/dev/mydev` with `O_NONBLOCK` and calls `read()`, but the program hangs forever instead of returning immediately. What did the driver author forget to check in `my_read()`?
8. A user-space program calls `lseek(fd, 0, SEEK_SET)` on a serial-like char driver and it succeeds, even though seeking makes no sense for this device. How should the driver disable seeking?

## Solutions and Explanations
1. **4 fields:** 8-bit magic `type`, 8-bit ordinal `nr`, 2-bit direction (`_IOC_READ | _IOC_WRITE`), and 14-bit `sizeof(datatype)`.
2. **`-ENOTTY`** is the POSIX-standard error meaning "Inappropriate ioctl for device."
3. **`TASK_INTERRUPTIBLE`** can be woken by signals; **`TASK_UNINTERRUPTIBLE`** ignores signals until the condition becomes true.
4. **User-space `SIGIO` setup:** (1) Install `SIGIO` handler via `sigaction`/`signal`; (2) `fcntl(fd, F_SETOWN, getpid())`; (3) `fcntl(fd, F_SETFL, flags | FASYNC)`.
5. **Macros:**
   ```c
   #define MYDEV_MAGIC 'x'
   #define MYDEV_RESET      _IO(MYDEV_MAGIC, 0)
   #define MYDEV_SET_MODE   _IOW(MYDEV_MAGIC, 1, int)
   #define MYDEV_GET_STATUS _IOR(MYDEV_MAGIC, 2, struct my_status)
   ```
6. **Bug:** Calling `wait_event_interruptible()` while holding `spin_lock(&dev->lock)` is illegal because `wait_event_interruptible()` can sleep (`schedule()`), causing a deadlock/kernel panic.
7. **Fix:** The driver forgot to check `if (filp->f_flags & O_NONBLOCK) return -EAGAIN;` before sleeping.
8. **Disable seeking:** Call `nonseekable_open(inode, filp);` in `open()` and set `.llseek = no_llseek` in `struct file_operations`.
