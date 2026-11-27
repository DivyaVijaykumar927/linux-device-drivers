# Linux Device Drivers, 3rd Edition (LDD3) — Master Index

Welcome to the **LDD3 Complete Learning Textbook**. This textbook transforms *Linux Device Drivers, 3rd Edition* (by Jonathan Corbet, Alessandro Rubini, and Greg Kroah-Hartman) into a structured, beginner-friendly, interview-ready self-study resource.

---

## Book Structure & Navigation

| Chapter | Title | Core Focus | Notes | Interview Prep | Exercises | Revision |
|---|---|---|---|---|---|---|
| **Ch 01** | An Introduction to Device Drivers | Mechanism vs. policy, kernel subsystems, char/block/net, security, GPLv2 | [Notes](file:///home/divya/.gemini/antigravity/scratch/LDD3_Learning_Textbook/Chapter_01/Chapter_01_Complete_Notes.md) | [Interview](file:///home/divya/.gemini/antigravity/scratch/LDD3_Learning_Textbook/Chapter_01/Chapter_01_Interview_Preparation.md) | [Exercises](file:///home/divya/.gemini/antigravity/scratch/LDD3_Learning_Textbook/Chapter_01/Chapter_01_Practice_Exercises.md) | [Revision](file:///home/divya/.gemini/antigravity/scratch/LDD3_Learning_Textbook/Chapter_01/Chapter_01_Revision_Sheet.md) |
| **Ch 02** | Building and Running Modules | `hello.c`, kbuild, `insmod`/`modprobe`/`rmmod`, `EXPORT_SYMBOL`, `module_param` | `Chapter_02/` | `Chapter_02/` | `Chapter_02/` | `Chapter_02/` |
| **Ch 03** | Char Drivers | `scull`, `dev_t`, `cdev`, `file_operations`, `copy_to_user`/`copy_from_user` | `Chapter_03/` | `Chapter_03/` | `Chapter_03/` | `Chapter_03/` |
| **Ch 04** | Debugging Techniques | `printk`, `/proc`, `seq_file`, `strace`, Oops analysis, `kdb`/`kgdb` | `Chapter_04/` | `Chapter_04/` | `Chapter_04/` | `Chapter_04/` |
| **Ch 05** | Concurrency and Race Conditions | Semaphores, mutexes, completions, spinlocks, atomic ops, seqlocks, RCU | `Chapter_05/` | `Chapter_05/` | `Chapter_05/` | `Chapter_05/` |
| **Ch 06** | Advanced Char Driver Operations | `ioctl`, blocking I/O, wait queues, `poll`/`select`, `fasync`, `llseek` | `Chapter_06/` | `Chapter_06/` | `Chapter_06/` | `Chapter_06/` |
| **Ch 07** | Time, Delays, and Deferred Work | `jiffies`, `HZ`, `udelay`/`msleep`, kernel timers, tasklets, workqueues | `Chapter_07/` | `Chapter_07/` | `Chapter_07/` | `Chapter_07/` |
| **Ch 08** | Allocating Memory | `kmalloc`, GFP flags, slab allocator, `get_free_pages`, `vmalloc`, per-CPU | `Chapter_08/` | `Chapter_08/` | `Chapter_08/` | `Chapter_08/` |
| **Ch 09** | Communicating with Hardware | I/O ports (`inb`/`outb`), I/O memory (`ioremap`, `readl`/`writel`), barriers | `Chapter_09/` | `Chapter_09/` | `Chapter_09/` | `Chapter_09/` |
| **Ch 10** | Interrupt Handling | `request_irq`, ISR rules, top/bottom halves, shared IRQs, ring buffers | `Chapter_10/` | `Chapter_10/` | `Chapter_10/` | `Chapter_10/` |
| **Ch 11** | Data Types in the Kernel | Fixed-width types (`u32`), endianness, alignment, `struct list_head`, `container_of` | `Chapter_11/` | `Chapter_11/` | `Chapter_11/` | `Chapter_11/` |
| **Ch 12** | PCI Drivers | PCI config space, BARs, `pci_driver`, `probe`/`remove`, MSI, ISA/PC104 | `Chapter_12/` | `Chapter_12/` | `Chapter_12/` | `Chapter_12/` |
| **Ch 13** | USB Drivers | USB topology, endpoints, `urb`, `usb_driver`, `usb_bulk_msg` | `Chapter_13/` | `Chapter_13/` | `Chapter_13/` | `Chapter_13/` |
| **Ch 14** | The Linux Device Model | `kobject`, `kset`, `sysfs`, `bus_type`, `device`, `class`, `udev`, firmware | `Chapter_14/` | `Chapter_14/` | `Chapter_14/` | `Chapter_14/` |
| **Ch 15** | Memory Mapping and DMA | Page tables, VMA, `mmap`, `remap_pfn_range`, `get_user_pages`, DMA API | `Chapter_15/` | `Chapter_15/` | `Chapter_15/` | `Chapter_15/` |
| **Ch 16** | Block Drivers | `gendisk`, `block_device_operations`, `request_queue`, `bio` | `Chapter_16/` | `Chapter_16/` | `Chapter_16/` | `Chapter_16/` |
| **Ch 17** | Network Drivers | `snull`, `net_device`, `sk_buff`, NAPI, packet TX/RX, MAC resolution | `Chapter_17/` | `Chapter_17/` | `Chapter_17/` | `Chapter_17/` |
| **Ch 18** | TTY Drivers | `tty_driver`, `tty_operations`, line disciplines, `termios` | `Chapter_18/` | `Chapter_18/` | `Chapter_18/` | `Chapter_18/` |
