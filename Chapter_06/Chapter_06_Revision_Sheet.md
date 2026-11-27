# Chapter 6 Quick Revision Sheet — Advanced Char Driver Operations

## Key Definitions (One-Liners)
- **`ioctl`:** Device-specific control channel outside `read`/`write`.
- **Wait Queue (`wait_queue_head_t`):** Kernel list of processes sleeping until an event occurs.
- **`O_NONBLOCK`:** File flag instructing the driver to return `-EAGAIN` instead of sleeping.
- **`-ERESTARTSYS`:** Return value indicating a sleeping syscall was interrupted by a signal.
- **`poll_wait()`:** Registers a driver's wait queue with VFS `poll_table` (does NOT sleep).
- **`SIGIO` / `fasync`:** Asynchronous signal sent by a driver to user space when I/O is ready.
- **`llseek`:** `file_operations` method that updates `filp->f_pos` (`loff_t`).

## Important APIs

| API / Macro | Purpose | Return Value |
|---|---|---|
| `_IO(type, nr)` / `_IOR` / `_IOW` / `_IOWR` | Construct 32-bit `ioctl` command | `unsigned int` |
| `access_ok(addr, size)` | Validate user-space pointer | `1` (ok) / `0` (bad -> `-EFAULT`) |
| `capable(CAP_SYS_ADMIN)` | Check process capability/permission | `true` / `false` (`-EPERM`) |
| `wait_event_interruptible(wq, cond)` | Sleep until `cond` is true or signal | `0` or `-ERESTARTSYS` |
| `wake_up_interruptible(&wq)` | Wake all `TASK_INTERRUPTIBLE` waiters | `void` |
| `poll_wait(filp, &wq, wait)` | Register `wq` with `poll_table` | `void` |
| `fasync_helper(fd, filp, mode, &fa)` | Add/remove `filp` from async list | `<0` error, `0` no change, `>0` changed |
| `kill_fasync(&fa, SIGIO, POLL_IN)` | Send `SIGIO` to registered processes | `void` |
| `nonseekable_open(inode, filp)` | Mark file as non-seekable | `0` |
| `atomic_dec_and_test(&v)` | Decrement `atomic_t` and test if 0 | `true` if 0, `false` otherwise |

## Chapter at a Glance

```mermaid
flowchart TD
    A["Chapter 6: Advanced Char Driver Ops"] --> B["ioctl (Control)"]
    A --> C["Blocking / Nonblocking I/O"]
    A --> D["poll / select (Multiplexing)"]
    A --> E["fasync / SIGIO (Async)"]
    A --> F["llseek & Access Control"]
    B --> B1["_IO, _IOR, _IOW, _IOWR"]
    B --> B2["unlocked_ioctl & compat_ioctl"]
    C --> C1["wait_event_interruptible / wake_up_interruptible"]
    C --> C2["O_NONBLOCK -> -EAGAIN"]
    D --> D1["poll_wait + POLLIN/POLLOUT"]
    E --> E1["fasync_helper + kill_fasync"]
    F --> F1["nonseekable_open & atomic_t single-open"]
```
