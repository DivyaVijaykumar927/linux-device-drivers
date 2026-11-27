# Chapter 4 Practice Exercises — Debugging Techniques

## Conceptual Questions
1. Explain the 8 `printk()` loglevels (`KERN_EMERG` to `KERN_DEBUG`) and how `console_loglevel` decides what appears on the console.
2. What happens when `printk()`'s circular ring buffer (`__LOG_BUF_LEN`) fills up?
3. Why is `CONFIG_KALLSYMS` important when reading an Oops message?

## Code-Based Questions
4. **Spot the bug** in this `printk()` call:
   ```c
   printk(KERN_DEBUG, "Value is %d\n", val);
   ```
5. **Write a `PDEBUG` macro** that prints to `printk(KERN_DEBUG ...)` in kernel space, `fprintf(stderr, ...)` in userspace, and compiles to nothing when `MY_DEBUG` is not defined.

## Debugging Exercises
6. You see the following in `dmesg`:
   ```text
   BUG: unable to handle kernel NULL pointer dereference at 0000000000000008
   RIP: 0010:[<ffffffffa0012034>] [<ffffffffa0012034>] scull_read+0x14/0x60 [scull]
   ```
   What does `0000000000000008` tell you, and what command do you run on `scull.ko` to find the exact C line?

## Practical Linux Exercises
7. Check your current `console_loglevel` using `/proc/sys/kernel/printk`, and temporarily set it to `8` so all debug messages appear on the console.
8. Run `strace -e trace=open,read,close ls /dev/null` and identify the file descriptor returned by `open()`.

---

## Solutions and Explanations
1. Loglevels are `0` (`KERN_EMERG`) to `7` (`KERN_DEBUG`). A message is printed to the console if `msg_level < console_loglevel`.
2. It wraps around and overwrites the oldest unread messages.
3. Without `CONFIG_KALLSYMS`, Oops backtraces only show raw hex addresses instead of function names.
4. There should be **no comma** after `KERN_DEBUG`: `printk(KERN_DEBUG "Value is %d\n", val);`.
5. See Section 2.4 (`PDEBUG` macro) in `Chapter_04_Complete_Notes.md`.
6. `0x8` means dereferencing a struct pointer that is `NULL` at field offset `8`. Run `objdump -d -S scull.ko` and inspect `scull_read + 0x14`.
7. `cat /proc/sys/kernel/printk` and `echo 8 | sudo tee /proc/sys/kernel/printk`.
8. `strace` prints `open("/dev/null", O_RDONLY) = 3` (fd `3`).
