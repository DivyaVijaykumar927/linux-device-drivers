# Appendix E: Master Kernel & Driver Interview Question Bank

1. **Mechanism vs. Policy (Ch 1):** Why should a driver provide mechanism, not policy?
2. **Kernel vs. User Space (Ch 2):** Why can't you call `printf()` or `malloc()` or use floating-point math in a kernel module?
3. **`copy_to_user` vs. `memcpy` (Ch 3):** Why must you use `copy_to_user()`/`copy_from_user()` instead of `memcpy()` for user pointers?
4. **Oops Debugging (Ch 4):** What is a kernel Oops, and how do you map an Oops instruction pointer address back to a C source line?
5. **Spinlock vs. Mutex (Ch 5):** When must you use a spinlock instead of a mutex, and why is sleeping while holding a spinlock fatal?
6. **Blocking I/O (Ch 6):** How do `wait_event_interruptible()` and `wake_up_interruptible()` work, and why should you check `-ERESTARTSYS`?
7. **Tasklet vs. Workqueue (Ch 7, 10):** What is the key difference between a tasklet and a workqueue for bottom-half interrupt processing?
8. **`kmalloc` vs. `vmalloc` (Ch 8):** Compare `kmalloc(GFP_KERNEL)`, `kmalloc(GFP_ATOMIC)`, and `vmalloc()` in terms of physical contiguity, sleeping, and performance.
9. **Memory Barriers (Ch 9):** Why can't you just dereference a pointer to MMIO device registers without `ioremap()` + `readl()`/`writel()`?
10. **Shared IRQs (Ch 10):** How does `IRQF_SHARED` work, and what must every shared interrupt handler check?
11. **`container_of` (Ch 11):** How does `container_of(ptr, type, member)` work under the hood?
12. **PCI `probe` (Ch 12):** Walk through the exact steps a PCI driver's `probe()` function performs.
13. **USB URBs (Ch 13):** What is a `struct urb`, and what are the 4 USB endpoint transfer types?
14. **Device Model (Ch 14):** Explain how `kobject`, `sysfs`, `bus_type`, `device`, `device_driver`, and `udev` work together when you plug in a device.
15. **Coherent vs. Streaming DMA (Ch 15):** Explain the difference between `dma_alloc_coherent()` and `dma_map_single()` with respect to CPU caches.
16. **Block vs. Char (Ch 16):** What is `struct bio` vs `struct request`, and why do block drivers use I/O schedulers?
17. **NAPI & `sk_buff` (Ch 17):** How does NAPI mitigate receive interrupt storms, and how does `sk_buff` avoid copying packet data across network layers?
18. **TTY Line Discipline (Ch 18):** What is the role of the TTY line discipline between the TTY core and a TTY driver?
