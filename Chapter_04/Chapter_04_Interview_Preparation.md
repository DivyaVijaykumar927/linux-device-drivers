# Chapter 4 Interview Preparation — Debugging Techniques

## Beginner Questions

### 1. How is `printk()` different from `printf()`?
- **Answer:** `printk()` runs in kernel space, writes to an in-memory circular ring buffer (`__LOG_BUF_LEN`), supports 8 severity loglevels (`KERN_EMERG` `0` to `KERN_DEBUG` `7`), and can be called safely from any context including interrupt handlers (it does not sleep). `printf()` runs in userspace (`glibc`), writes to `stdout` (buffered), and cannot be used in the kernel.

### 2. Why is there no comma between `KERN_INFO` and the format string in `printk(KERN_INFO "Hello\n")`?
- **Answer:** `KERN_INFO` is a preprocessor macro that expands to a string literal (`"<6>"`). C automatically concatenates adjacent string literals at compile time into `"<6>Hello\n"`.

### 3. What is the difference between `dmesg` and `cat /proc/kmsg`?
- **Answer:** `cat /proc/kmsg` reads from the kernel log buffer like a FIFO and **consumes** the messages (and blocks waiting for new ones). `dmesg` uses the `syslog` system call to dump the entire circular buffer **without** flushing/consuming it.

### 4. What does `strace` do, and when is it useful for driver debugging?
- **Answer:** `strace` intercepts and logs every system call made by a userspace process, along with arguments, return values, and `errno`. It is useful to quickly determine whether a failure happened in userspace (e.g., wrong device path or flags) or in the kernel driver (e.g., `open()` or `ioctl()` returning `-ENODEV` or `-EINVAL`).

---

## Intermediate Questions

### 5. What do the magic hex values `0xa5a5a5a5` and `0x6b6b6b6b` mean in a kernel Oops?
- **Answer:** They are slab allocator poison patterns enabled by `CONFIG_DEBUG_SLAB`.
  - `0xa5` fills newly allocated, uninitialized memory. Seeing `0xa5a5a5a5` means your driver is reading **uninitialized** memory.
  - `0x6b` fills freed memory. Seeing `0x6b6b6b6b` means **use-after-free** (accessing memory after `kfree()`).

### 6. Why should you use `seq_file` instead of a plain `read_proc` callback for `/proc` files?
- **Answer:** A plain `read_proc` callback only receives a single `PAGE_SIZE` (4 KB) buffer, making multi-page output error-prone and vulnerable to buffer overflows. `seq_file` provides a clean iterator (`start`, `next`, `stop`, `show`) that handles arbitrary-sized output, `lseek()`, and partial reads safely.

### 7. How do you prevent `printk()` from flooding the console or hanging a system?
- **Answer:** Wrap high-frequency `printk()` calls with `if (printk_ratelimit())`, which throttles output based on `/proc/sys/kernel/printk_ratelimit` and `printk_ratelimit_burst`.

### 8. What is `CONFIG_DEBUG_SPINLOCK_SLEEP` (modern `CONFIG_DEBUG_ATOMIC_SLEEP`)?
- **Answer:** It checks whether kernel code calls a function that *might* sleep (e.g., `kmalloc(..., GFP_KERNEL)`, `copy_to_user()`, `msleep()`) while holding a spinlock or in atomic context. It warns even if the call didn't actually sleep on that execution.

---

## Advanced Questions

### 9. Walk through how you would debug a Kernel Oops in your driver.
- **Answer:**
  1. Capture the full Oops output (via `dmesg`, serial console, or netconsole).
  2. Check **`EIP` / `RIP`** (e.g., `my_func+0x12/0x40`) and the faulting address (e.g., `00000000` = NULL pointer, `0x6b6b6b6b` = use-after-free).
  3. Check **`Modules linked in:`** and **`Call Trace:`** (requires `CONFIG_KALLSYMS` for symbol names).
  4. Use `objdump -d -S my_driver.ko` (or `addr2line` / `gdb`) to map `my_func+0x12` to the exact C source line.

### 10. Compare `gdb /proc/kcore`, `kdb`, and `kgdb`.
- **Answer:**
  - `gdb /usr/src/linux/vmlinux /proc/kcore`: Read-only inspection of live kernel memory; cannot set breakpoints or single-step.
  - `kdb`: Built-in kernel debugger; works on a single machine via console/serial; can set breakpoints and inspect memory, but is assembly-level.
  - `kgdb`: Two-machine (or VM) remote source-level debugging; `gdb` on the host connects to the `kgdb` stub on the target over serial/Ethernet, allowing full C source stepping and variable inspection.

---

## Scenario-Based Questions

### 11. You load your driver, and the entire Linux system freezes—keyboard, mouse, and SSH are unresponsive. How do you diagnose it?
- **Answer:**
  - Likely an infinite loop with interrupts disabled, or a spinlock deadlock.
  - Enable `CONFIG_MAGIC_SYSRQ`, `CONFIG_DEBUG_SPINLOCK`, and `CONFIG_DEBUG_SPINLOCK_SLEEP`.
  - Use **Magic SysRq** (`Alt + SysRq + p` to dump registers, `t` to dump task stacks, `s`/`u`/`b` to safely sync, remount read-only, and reboot).
  - Alternatively, connect a serial console or `kgdb` to inspect where the CPU is stuck.

---

## Common Misconceptions to Avoid
- Thinking `CONFIG_DEBUG_KERNEL` enables all debugging checks by itself (it only unlocks the menu).
- Calling `printk()` without `\n` and wondering why it doesn't flush to the console immediately.
- Assuming `gdb` on `/proc/kcore` can set breakpoints in a live kernel.
