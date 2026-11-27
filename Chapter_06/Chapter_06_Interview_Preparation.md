# Chapter 6 Interview Preparation — Advanced Char Driver Operations

## Beginner Questions

### 1. What is `ioctl` and why is it used?
**Answer:** `ioctl` (Input/Output Control) is a system call and `file_operations` method used for device-specific control operations that do not fit into standard `read()`/`write()` data transfers (e.g., ejecting media, setting baud rates, resetting hardware).

### 2. What is the difference between `wait_event()` and `wait_event_interruptible()`?
**Answer:** `wait_event()` puts the process into `TASK_UNINTERRUPTIBLE` sleep, meaning it cannot be woken by signals (even `Ctrl+C` or `kill -9`). `wait_event_interruptible()` puts the process into `TASK_INTERRUPTIBLE` sleep, allowing signals to wake it up (returning `-ERESTARTSYS`). Drivers should almost always use `wait_event_interruptible()`.

### 3. What should a driver return when `O_NONBLOCK` is set and no data is available?
**Answer:** `-EAGAIN` ("Try again").

---

## Intermediate Questions

### 4. Why do we use `_IO`, `_IOR`, `_IOW`, and `_IOWR` macros for `ioctl` command numbers?
**Answer:** They encode four fields into a 32-bit command number: an 8-bit magic number (`type`), an 8-bit command number (`nr`), a 2-bit direction (`_IOC_NONE`, `_IOC_READ`, `_IOC_WRITE`), and a 14-bit data size (`sizeof(datatype)`). This prevents command collisions across different drivers and lets the driver validate the magic number and buffer size before accessing user-space memory.

### 5. What is the difference between `ioctl`, `unlocked_ioctl`, and `compat_ioctl`?
**Answer:**
- `ioctl` (Linux 2.6.10, LDD3): Took `(struct inode *, struct file *, unsigned int, unsigned long)` and was called while holding the Big Kernel Lock (BKL).
- `unlocked_ioctl` (modern kernels): Removed the BKL and dropped the `inode *` parameter; returns `long`.
- `compat_ioctl`: Called when a 32-bit user-space application issues an `ioctl` to a 64-bit kernel, allowing the driver to handle 32-bit vs. 64-bit struct layout differences.

### 6. Does `poll_wait()` put the calling process to sleep?
**Answer:** **No.** `poll_wait()` only registers the driver's wait queue with the VFS `poll_table`. The VFS puts the process to sleep only after checking all file descriptors in the `poll`/`select` call and finding none ready.

---

## Advanced Questions

### 7. Explain `-ERESTARTSYS`. What happens when a driver returns it?
**Answer:** When `wait_event_interruptible()` is interrupted by a signal, it returns non-zero, and the driver returns `-ERESTARTSYS` to the VFS. The kernel's signal-handling layer intercepts `-ERESTARTSYS` (user space never sees it) and either transparently restarts the system call after the signal handler runs (if `SA_RESTART` is set) or converts it to `-EINTR` for user space.

### 8. Why is `prepare_to_wait()` + `finish_wait()` needed instead of manually setting `current->state`?
**Answer:** Manually checking a condition and then sleeping risks a **lost wakeup** race condition if a wakeup occurs between checking the condition and calling `schedule()`. `prepare_to_wait()` atomically adds the process to the wait queue and sets `current->state = TASK_INTERRUPTIBLE` *before* the condition is re-checked, ensuring any wakeup after that point sets the state back to `TASK_RUNNING` so `schedule()` will not sleep.

---

## Scenario-Based Questions

### 9. Scenario: Your driver's `read()` sleeps on a wait queue, but you notice `Ctrl+C` doesn't kill the process. Why?
**Answer:** The driver is likely using `wait_event()` (`TASK_UNINTERRUPTIBLE`) instead of `wait_event_interruptible()` (`TASK_INTERRUPTIBLE`), or it is ignoring a non-zero return value from `wait_event_interruptible()` instead of returning `-ERESTARTSYS`.

### 10. Scenario: 10 threads are sleeping on a wait queue, and 1 byte of data arrives. All 10 wake up, 1 reads the byte, and 9 go back to sleep. How do you fix this "thundering herd"?
**Answer:** Use **exclusive waits** (`prepare_to_wait_exclusive()`), which marks the waiters with `WQ_FLAG_EXCLUSIVE` so `wake_up_interruptible()` wakes only one exclusive waiter at a time.

---

## Common Misconceptions to Avoid
- **Misconception:** `poll_wait()` blocks/sleeps. **Reality:** It only registers the wait queue.
- **Misconception:** `_IOR` means the driver is reading from user space. **Reality:** Direction is from **user space's perspective** (`_IOR` = user space reads from driver).
- **Misconception:** You can call `wait_event_interruptible()` while holding a spinlock. **Reality:** Sleeping while holding a spinlock causes deadlocks/kernel panics.

## Key Points Interviewers Test
1. `_IO*` macros and `access_ok()` / `capable()`.
2. `wait_event_interruptible()` vs `wait_event()`, `-ERESTARTSYS`, and `O_NONBLOCK` (`-EAGAIN`).
3. `poll_wait()` non-blocking behavior and `POLLIN`/`POLLOUT` masks.
4. `fasync_helper()` + `kill_fasync()` for `SIGIO`.
