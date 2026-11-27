# Appendix A: Complete LDD3 Glossary

| Term | Technical Meaning | Simple Meaning | Chapter |
|---|---|---|---|
| **API** | Application Programming Interface | Standard set of functions/structs exposed to code | Ch 1 |
| **BAR** | Base Address Register in PCI config space | Hardware register telling OS where a PCI device's memory/ports live | Ch 12 |
| **BDF** | Bus:Device.Function PCI address | Unique address of a PCI device on the system | Ch 12 |
| **`bio`** | Block I/O structure representing an active block transfer | A single disk read/write request unit | Ch 16 |
| **Bottom Half** | Deferred interrupt work (tasklet, workqueue, softirq) | Heavy work pushed out of the fast interrupt handler | Ch 7, 10 |
| **`cdev`** | Kernel struct representing a character device | The kernel's internal handle for a char driver | Ch 3 |
| **Char Device** | Device accessed sequentially as a byte stream via `/dev` | Byte-stream device (serial port, keyboard) | Ch 1, 3 |
| **Completion** | Synchronization primitive for one thread waiting on another | A one-shot "I'm done!" signal between threads | Ch 5 |
| **`container_of`** | Macro returning the parent struct from a pointer to an embedded member | Finds the outer box given a pointer to something inside it | Ch 3, 11 |
| **DMA** | Direct Memory Access; hardware transfers data to/from RAM without CPU | Device copies data directly to RAM while CPU does other work | Ch 15 |
| **`dev_t`** | 32-bit kernel type encoding major (12-bit) and minor (20-bit) numbers | Unique ID number for a device node | Ch 3 |
| **GFP Flags** | `Get Free Pages` flags (`GFP_KERNEL`, `GFP_ATOMIC`) | Rules telling `kmalloc` whether it is allowed to sleep | Ch 8 |
| **GPLv2** | GNU General Public License v2 | Open-source license used by the Linux kernel | Ch 1, 2 |
| **`HZ`** | Timer interrupt frequency (ticks per second) | How many times per second the kernel clock ticks | Ch 7 |
| **`ioctl`** | Input/Output Control system call | Custom command channel for device-specific operations | Ch 6 |
| **IRQ** | Interrupt Request line | Hardware wire a device uses to signal the CPU | Ch 10 |
| **`jiffies`** | Global counter incremented on every timer tick | Kernel's running tick counter since boot | Ch 7 |
| **`kobject`** | Base object of the Linux device model (`sysfs` + refcounting) | Building block for everything in `/sys` | Ch 14 |
| **Mechanism vs. Policy** | *What* hardware can do vs. *how* it is used | Driver provides capabilities; user space decides rules | Ch 1 |
| **MMIO** | Memory-Mapped I/O | Device registers mapped into normal memory address space | Ch 9 |
| **Mutex** | Sleeping mutual-exclusion lock | A lock that puts waiting threads to sleep | Ch 5 |
| **NAPI** | New API for network packet reception (polling under high load) | Switches from interrupts to polling when packets flood in | Ch 17 |
| **Oops** | Non-fatal kernel fault report (prints registers and stack trace) | Kernel crash report for a buggy driver | Ch 4 |
| **PMIO** | Port-Mapped I/O (`inb`/`outb`) | Separate I/O address space accessed via special CPU instructions | Ch 9 |
| **RCU** | Read-Copy-Update | Lock-free read synchronization where writers copy and swap pointers | Ch 5 |
| **`sk_buff`** | Socket Buffer (`skb`) representing a network packet | The kernel's packet container | Ch 17 |
| **Spinlock** | Busy-waiting mutual-exclusion lock (never sleeps) | A lock that spins in a tight loop; safe in interrupt context | Ch 5 |
| **Top Half** | The immediate Interrupt Service Routine (ISR) | Fast handler that runs immediately when hardware interrupts | Ch 10 |
| **`urb`** | USB Request Block | Standard packet/transfer request sent to a USB device | Ch 13 |
| **VFS** | Virtual File System | Kernel layer providing uniform `open`/`read`/`write` across filesystems/devices | Ch 1, 3 |
| **VMA** | Virtual Memory Area (`struct vm_area_struct`) | A contiguous region of a process's virtual address space | Ch 15 |
| **Wait Queue** | List of processes sleeping until a condition becomes true | Waiting room for processes doing blocking I/O | Ch 6 |
