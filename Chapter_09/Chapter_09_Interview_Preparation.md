# Chapter 9 Interview Preparation — Communicating with Hardware

## Beginner Questions

**1. What is the difference between I/O Ports (PMIO) and I/O Memory (MMIO)?**
- **PMIO (Port-Mapped I/O):** Uses a separate address space (e.g., 64-KB `0x0000`–`0xFFFF` on x86) and special CPU instructions (`IN`/`OUT`). Accessed in Linux via `inb()`/`outb()`, etc., after `request_region()`.
- **MMIO (Memory-Mapped I/O):** Device registers share the same physical address space as system RAM and are accessed using normal load/store instructions. Accessed in Linux via `ioremap()` + `ioread8()`/`iowrite8()` (or `readb()`/`writeb()`) after `request_mem_region()`.
- **Which is preferred?** MMIO is preferred on modern architectures (PCI/PCIe, ARM) because it requires no special CPU instructions and allows better compiler optimization.

**2. Why must you call `request_region()` or `request_mem_region()` before accessing hardware?**
- To claim exclusive ownership of the hardware resource in the kernel's resource tree (`/proc/ioports` or `/proc/iomem`). Without it, two drivers could simultaneously write to the same device registers, causing data corruption or hardware lockups.

**3. Why is `check_region()` deprecated?**
- Because checking availability and then calling `request_region()` is **not atomic**—another driver could claim the region in between (a classic TOCTOU race condition). `request_region()` atomically checks and allocates.

---

## Intermediate Questions

**4. Why can't you simply dereference a physical address (or even the pointer returned by `ioremap()`) directly in a Linux driver?**
1. **Virtual Memory / MMU:** The kernel runs with the MMU enabled; dereferencing a raw physical address causes a page fault or accesses unrelated RAM. `ioremap()` creates kernel page table entries for the physical I/O range.
2. **Portability & Compiler Safety:** Even after `ioremap()`, direct pointer dereferencing is non-portable (some architectures require special bus-width instructions or endianness handling) and risks compiler optimizations. Always use `ioread8()`/`iowrite8()` or `readl()`/`writel()`.

**5. What is the difference between `barrier()`, `rmb()`, `wmb()`, and `mb()`?**
- `barrier()`: **Compiler-only** barrier. Prevents the compiler from caching values in registers or reordering instructions across it, but the CPU hardware can still reorder at runtime.
- `rmb()`: **Read memory barrier** (compiler + hardware). Ensures all reads before `rmb()` complete before any reads after `rmb()`.
- `wmb()`: **Write memory barrier** (compiler + hardware). Ensures all writes before `wmb()` complete before any writes after `wmb()`.
- `mb()`: **Full memory barrier** (compiler + hardware). Orders both reads and writes.

**6. How does `ioport_map()` help driver portability?**
- Some hardware exists in both PMIO and MMIO variants. `ioport_map(port, count)` remaps allocated I/O ports so they can be accessed with `ioread8()`/`iowrite8()` just like MMIO, allowing the driver to share one unified code path.

---

## Advanced Questions

**7. Why is `volatile` insufficient for accessing hardware registers?**
- `volatile` only tells the **compiler** not to cache a variable in a CPU register or eliminate accesses. It does **not** emit hardware memory barrier instructions, so modern out-of-order CPUs can still reorder reads/writes across `volatile` accesses.

**8. What is the difference between `ioread32_rep()` / `insl()` and `memcpy_fromio()`?**
- `ioread32_rep(addr, buf, count)` / `insl(port, addr, count)` read `count` values from the **same** single register address (e.g., a hardware FIFO) into a buffer.
- `memcpy_fromio(dest, src, count)` copies a **contiguous block** of I/O memory (incrementing `src` address) into RAM.

---

## Scenario-Based Questions

**9. Scenario:** You load your driver and `request_region(0x378, 8, "my_driver")` returns `NULL`. How do you debug this?
- **Answer:** Check `/proc/ioports` (`cat /proc/ioports | grep 378`) to see which driver already owns the range (e.g., `parport_pc`). Unload the conflicting module (`rmmod parport_pc`) or configure your driver to use a different base address.

**10. Scenario:** Your driver writes a DMA source address, transfer size, and then writes `DEV_GO` to a control register, but the hardware occasionally reads from the previous DMA address. What is wrong and how do you fix it?
- **Answer:** The CPU or compiler reordered the `DEV_GO` write ahead of the address/size writes. Insert `wmb()` immediately before writing `DEV_GO`.

---

## Common Misconceptions to Avoid
- Thinking `wmb()` flushes data all the way to physical RAM/disk—it only enforces **ordering** of writes visible to hardware/other CPUs.
- Using `inb`/`outb` on 64-bit ports—there is **no** 64-bit port I/O (`inl`/`outl` is the 32-bit maximum).
- Forgetting `iounmap()` and `release_mem_region()` on module unload or error paths (causes resource leaks).

## Key Points Interviewers Test
- PMIO vs MMIO trade-offs and kernel APIs.
- Compiler vs hardware memory barriers.
- Atomic resource allocation (`request_region` vs `check_region`).
- Proper `ioremap()` + accessor usage (`ioread32`/`iowrite32`).
