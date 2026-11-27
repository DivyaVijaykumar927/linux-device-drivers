# Chapter 9 Practice Exercises — Communicating with Hardware

## Conceptual Questions
1. Explain why hardware I/O registers cannot be cached by the CPU, and how Linux prevents hardware caching of MMIO regions.
2. Why do non-x86 architectures (like ARM or PowerPC) still support `inb()`/`outb()` in Linux even though their CPUs have no `IN`/`OUT` instructions?
3. What is the purpose of the `_p` suffix in `inb_p()` and `outb_p()`?

## Code-Based Questions
4. Write a minimal kernel module `init` and `exit` function that safely claims 4 I/O ports starting at `0x300` named `"my_io_dev"`, writes `0x5A` to `0x300`, and cleanly releases the ports on unload.
5. Write a C snippet that maps a 4-KB MMIO region at physical address `0xFE000000`, writes `0x1` to offset `0x04`, issues a write memory barrier, writes `0x80` to offset `0x00`, and unmaps/releases everything cleanly.

## Debugging Exercises
6. Spot the 3 bugs in this driver initialization code:
```c
if (check_mem_region(0xD0000, 0x1000) == 0) {
    request_mem_region(0xD0000, 0x1000, "buggy");
}
u32 *regs = (u32 *)0xD0000;
*regs = 0x1;
```

## Practical Linux Exercises
7. Run `cat /proc/ioports` and `cat /proc/iomem` on your Linux machine. Identify which driver owns the keyboard controller (`0x60`/`0x64` on x86) or PCI host bridge.
8. Inspect `<asm/io.h>` (or `arch/x86/include/asm/io.h` in kernel source) to see how `outb_p` is implemented.

## Scenario-Based Questions
9. You are porting a driver that currently uses `inb()`/`outb()` on an x86 ISA card to a newer PCIe version of the same card that uses MMIO. How can you minimize code duplication between the two?

---

## Solutions and Explanations

1. **Caching:** I/O registers have side effects (reading may clear flags; writing triggers hardware actions). If cached, reads return stale values and writes never reach hardware. Linux configures page table entries created by `ioremap()` with caching disabled.
2. **Emulation:** Peripheral buses (like PCI) define an I/O address space. Non-x86 platforms map a dedicated region of their memory space through chipset logic to generate bus I/O cycles, hiding this behind `inb()`/`outb()`.
3. **Pausing I/O:** `_p` inserts a small delay (e.g., `outb` to port `0x80` on x86) after the I/O instruction for slow legacy (ISA) devices.
4. **I/O Port Module:**
```c
#include <linux/module.h>
#include <linux/ioport.h>
#include <asm/io.h>

static int __init my_init(void) {
    if (!request_region(0x300, 4, "my_io_dev"))
        return -EBUSY;
    outb(0x5A, 0x300);
    wmb();
    return 0;
}
static void __exit my_exit(void) {
    release_region(0x300, 4);
}
module_init(my_init);
module_exit(my_exit);
```
5. **MMIO Snippet:**
```c
if (!request_mem_region(0xFE000000, 4096, "my_mmio"))
    return -EBUSY;
void __iomem *base = ioremap(0xFE000000, 4096);
if (!base) {
    release_mem_region(0xFE000000, 4096);
    return -ENOMEM;
}
iowrite32(0x1, base + 0x04);
wmb();
iowrite32(0x80, base + 0x00);
/* On cleanup: */
iounmap(base);
release_mem_region(0xFE000000, 4096);
```
6. **3 Bugs:** (a) Uses deprecated, non-atomic `check_mem_region()` instead of checking the return value of `request_mem_region()`. (b) Never calls `ioremap()`—dereferences raw physical address `0xD0000`. (c) Dereferences a pointer directly instead of using `iowrite32()`/`writel()`.
7. **Practical:** On x86, `/proc/ioports` shows `0060-0060 : keyboard` and `0064-0064 : keyboard`.
8. **Practical:** On x86, `outb_p` executes `outb` followed by `outb %al, $0x80` (or `io_delay()`).
9. **Porting:** Use `ioport_map(port, count)` on the PMIO variant after `request_region()`, then use `ioread8()`/`iowrite8()` (etc.) for both PMIO and MMIO variants.
