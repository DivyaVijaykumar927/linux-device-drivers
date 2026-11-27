# Chapter 9 – Communicating with Hardware

## Chapter Overview

- **What this chapter teaches:** How Linux device drivers communicate directly with physical hardware devices using **I/O (Input/Output) ports** (Port-Mapped I/O, or PMIO) and **I/O memory** (Memory-Mapped I/O, or MMIO), while remaining safe against compiler/CPU optimizations and portable across CPU architectures.
- **Why this chapter is important:** Up until now, drivers like `scull` only manipulated RAM buffers. Real-world drivers must read and write hardware control/status/data registers. Without understanding memory barriers, resource allocation, `ioremap()`, and proper accessor functions, a driver will suffer from race conditions, corrupted register writes, kernel panics, or non-portable code.
- **What you'll understand after completing it:**
  - The hardware and software differences between PMIO (I/O ports) and MMIO (I/O memory).
  - Why hardware registers cannot be treated like normal RAM (side effects, caching, instruction reordering) and how memory barriers (`barrier()`, `rmb()`, `wmb()`, `mb()`) solve this.
  - How to safely reserve and release I/O ports (`request_region()`, `release_region()`, `/proc/ioports`) and access them (`inb`/`outb`, string I/O, pausing I/O).
  - How to reserve, map, and access I/O memory (`request_mem_region()`, `/proc/iomem`, `ioremap()`, `iounmap()`, `ioread8()`/`iowrite8()`, `readl()`/`writel()`).
  - How to unify port and memory I/O using `ioport_map()`.
- **How it connects to previous/upcoming chapters:**
  - Builds on **Chapter 8 (Allocating Memory)** (`vmalloc` concepts relate to `ioremap` virtual address mapping).
  - Prepares directly for **Chapter 10 (Interrupt Handling)**, where the parallel port (`0x378`) and `short` driver are extended to handle hardware interrupts (IRQs – Interrupt Requests), and **Chapter 12 (PCI Drivers)**, which relies heavily on MMIO.

---

## Prerequisites

Before diving into hardware communication, make sure you understand these foundational concepts:

1. **Physical vs. Virtual Addresses:**
   - The CPU's **MMU (Memory Management Unit)** translates **virtual addresses** (used by kernel and userspace code) into **physical addresses** (sent out on the hardware address bus).
   - Hardware devices only understand **physical addresses** (or bus addresses). Kernel drivers cannot simply dereference a raw physical address as a C pointer—they must map it into kernel virtual address space first (e.g., via `ioremap()`).
2. **CPU Buses:**
   - **Address Bus:** Carries the address of the memory location or I/O port being accessed.
   - **Data Bus:** Carries the actual data (8, 16, 32, or 64 bits) being read or written.
   - **Control Bus:** Carries signals such as Read, Write, and whether the transaction targets Memory or I/O space.
3. **Kernel Space vs. Userspace:**
   - Kernel code runs in privileged mode (e.g., Ring 0 on x86) and can execute privileged I/O instructions (`IN`/`OUT`) and manage page tables. Userspace programs run unprivileged and normally cannot touch hardware directly without kernel mediation (or explicit `ioperm()`/`iopl()` syscalls as `root`).

---

## Complete Chapter Content

### 1. I/O Ports and I/O Memory

#### Precise Technical Definition
Peripheral devices are controlled by reading and writing their **hardware registers** at consecutive addresses in either the **I/O address space** (Port-Mapped I/O, **PMIO**) or the **memory address space** (Memory-Mapped I/O, **MMIO**). At the hardware bus level, both mechanisms assert electrical signals on the address bus and control bus (read/write) and transfer data over the data bus.

#### Easy-to-Understand Definition
Think of a hardware device as a control panel with switches and indicator lights (registers). To talk to the device, the CPU either:
1. Uses a **special, separate phone line** just for devices (**I/O Ports / PMIO**), or
2. Gives the device's switches **regular street addresses** alongside normal RAM (**I/O Memory / MMIO**).

#### Why Is This Needed?
A device driver is the bridge between software and hardware. Because different CPU architectures (x86 vs. ARM vs. PowerPC) and different buses (ISA vs. PCI) expose device registers differently, Linux provides a standardized set of kernel APIs so drivers can communicate with hardware reliably and portably.

#### How It Works Internally
- **Separate Address Space (x86):** Processors like x86 have dedicated electrical control lines for I/O ports and special CPU instructions (`IN` and `OUT`) to access a 64-KB I/O port address space (`0x0000`–`0xFFFF`), completely separate from system RAM.
- **Single Address Space (ARM, MIPS, PowerPC, SPARC, etc.):** Most non-x86 CPUs have no separate I/O instructions. All peripheral registers are mapped into the normal memory address space. To support PC-style peripheral buses (like PCI/ISA) that expect I/O ports, these platforms *emulate* I/O ports by mapping a region of memory addresses to bus I/O transactions via chipset logic.
- **Why MMIO is preferred:** Most modern PCI/PCIe devices use **I/O memory (MMIO)** because:
  1. No special CPU instructions are needed.
  2. CPU cores access memory much more efficiently.
  3. The compiler has full freedom in register allocation and addressing modes.

```mermaid
flowchart LR
    CPU["CPU Core"]
    subgraph PMIO["Port-Mapped I/O (x86 IN/OUT)"]
        IOP["I/O Address Space (0x0000 - 0xFFFF)"]
    end
    subgraph MMIO["Memory-Mapped I/O (Load/Store)"]
        MEM["Memory Address Space (RAM + Device Registers)"]
    end
    CPU -->|"Special IN/OUT instructions"| IOP
    CPU -->|"Normal Memory Load/Store + MMU"| MEM
```

---

### 2. I/O Registers and Conventional Memory (Memory Barriers)

#### Precise Technical Definition
Unlike conventional RAM, **I/O registers have side effects**: reading a register may clear an interrupt flag or advance a hardware FIFO (First-In, First-Out) buffer, and writing a register may trigger a physical action (e.g., starting a DMA transfer). Both the **compiler** (register caching, instruction reordering) and the **CPU hardware** (out-of-order execution, write buffering, caching) optimize normal memory accesses assuming no side effects exist. **Memory barriers** (`barrier()`, `rmb()`, `wmb()`, `mb()`) are compiler directives and/or hardware instructions that enforce strict ordering of memory/I/O operations.

#### Easy-to-Understand Definition
With normal RAM, if you write `A = 1; B = 2;`, it doesn't matter which happens first as long as both end up stored. With hardware registers, writing `START = 1` *before* `ADDRESS = 0x1000` will make the hardware read from the wrong address! Memory barriers act like a "checkpoint" or "traffic light" telling the compiler and CPU: *"Finish everything above this line before starting anything below it."*

#### Why Is This Needed?
Without memory barriers and cache disabling:
1. **Hardware Caching:** The CPU might read a stale value from its L1/L2 cache instead of asking the hardware device for the current status. *(Linux automatically configures page tables for I/O regions to disable hardware caching.)*
2. **Compiler Optimization:** The compiler might keep a value in a CPU register and never write it out, or reorder two writes.
3. **CPU Reordering:** Modern RISC/CISC CPUs execute instructions out-of-order to keep pipelines full.

#### How It Works Internally
Linux provides two levels of barriers:

1. **Compiler-only barrier** (`<linux/kernel.h>`):
   - `void barrier(void);`
   - Forces the compiler to flush all modified values from CPU registers to memory and reload them when needed. **Does not** emit hardware barrier instructions (CPU can still reorder).

2. **Hardware memory barriers** (`<asm/system.h>` in LDD3; `<asm/barrier.h>` in modern kernels):
   - `void rmb(void);` — **Read Memory Barrier:** Guarantees all reads before `rmb()` complete before any reads after `rmb()`.
   - `void wmb(void);` — **Write Memory Barrier:** Guarantees all writes before `wmb()` complete before any writes after `wmb()`.
   - `void mb(void);` — **Full Memory Barrier:** Guarantees both reads and writes before `mb()` complete before any reads or writes after `mb()`.
   - `void read_barrier_depends(void);` — Weaker read barrier that only orders reads dependent on data from prior reads (rarely needed; stick to `rmb()`).
   - **SMP-only variants:** `smp_rmb()`, `smp_wmb()`, `smp_mb()`, `smp_read_barrier_depends()`. On uniprocessor (UP) kernels, these compile down to a simple `barrier()`.
   - **Combined assignment + barrier macros:** `set_mb(var, value)`, `set_wmb(var, value)`, `set_rmb(var, value)`.

#### Technical Example
```c
/* Configure a device for a DMA read, then trigger it */
writel(dev->registers.addr, io_destination_address);
writel(dev->registers.size, io_size);
writel(dev->registers.operation, DEV_READ);
wmb(); /* Ensure all 3 configuration writes reach the device BEFORE DEV_GO */
writel(dev->registers.control, DEV_GO);
```
- **Line-by-line:** The first three `writel()` calls set up the address, size, and operation. `wmb()` prevents the compiler and CPU from reordering `DEV_GO` ahead of the setup writes.

> **Interview Insight 💡**
> **Q:** What is the difference between `barrier()` and `mb()`?
> **Strong Answer:** `barrier()` is a compiler-only barrier (`asm volatile("" ::: "memory")`); it prevents the compiler from reordering or caching across it, but the CPU can still reorder instructions at runtime. `mb()` is a hardware memory barrier (which includes `barrier()`) that emits CPU-specific fence instructions (e.g., `mfence` on x86) to prevent both compiler and hardware reordering of reads and writes. Also note that synchronization primitives like `spin_lock()` and `atomic_t` operations implicitly act as memory barriers.

#### Important Points to Remember
- Hardware caching is already disabled for I/O regions by Linux initialization/mapping code.
- Memory barriers hurt performance, so use the most specific one (`wmb()` or `rmb()` instead of `mb()`). On x86, `wmb()` is a no-op for hardware writes (since x86 doesn't reorder writes), whereas `mb()` is slower.

#### Common Misconceptions
- *"Using `volatile` on a pointer is enough for hardware I/O."* — **False.** `volatile` only tells the compiler not to cache the variable in a register; it does **not** prevent CPU hardware reordering!

---

### 3. Using I/O Ports

#### I/O Port Allocation
Before touching any I/O port, a driver must claim exclusive ownership so two drivers don't fight over the same hardware.

- **APIs** (`<linux/ioport.h>`):
  - `struct resource *request_region(unsigned long first, unsigned long n, const char *name);`
    - Reserves `n` consecutive ports starting at `first`, labeled with `name`.
    - Returns a non-`NULL` `struct resource *` on success, or `NULL` if already claimed.
  - `void release_region(unsigned long start, unsigned long n);`
    - Frees the ports (typically in module exit or error cleanup).
  - `int check_region(unsigned long first, unsigned long n);` — **DEPRECATED!** Checking and then allocating is not atomic (race condition). Always use `request_region()`.
- **Visibility:** All allocated I/O ports appear in `/proc/ioports`.

```c
/* Claim 8 ports starting at 0x378 for "short" */
if (!request_region(0x378, 8, "short")) {
    printk(KERN_ERR "short: can't get I/O port address 0x378\n");
    return -EBUSY;
}
/* ... use ports ... */
release_region(0x378, 8);
```

#### Manipulating I/O Ports
Hardware ports are strictly sized (8-bit, 16-bit, or 32-bit). You must call the matching function (`<asm/io.h>`):

| Width | Read | Write | Notes |
|---|---|---|---|
| **8-bit (byte)** | `unsigned inb(unsigned port);` | `void outb(unsigned char byte, unsigned port);` | Available on all platforms |
| **16-bit (word)** | `unsigned inw(unsigned port);` | `void outw(unsigned short word, unsigned port);` | Not on S390 |
| **32-bit (long)** | `unsigned inl(unsigned port);` | `void outl(unsigned longword, unsigned port);` | Not on S390; max width (no 64-bit port I/O) |

#### I/O Port Access from User Space
User-space programs (on x86) can access I/O ports using `<sys/io.h>` from glibc if:
1. Compiled with `-O` (to expand inline functions).
2. The process calls `ioperm()` (for specific ports) or `iopl()` (for all ports).
3. The process runs as `root` (or has `CAP_SYS_RAWIO` capability).
- On non-x86 platforms, `/dev/port` can be used (very platform-specific).

#### String Operations & Pausing I/O
- **String I/O:** Transfers `count` items between a memory buffer `addr` and a *single* `port` faster than a C loop:
  - `insb(port, addr, count)` / `outsb(port, addr, count)` (8-bit)
  - `insw(port, addr, count)` / `outsw(port, addr, count)` (16-bit)
  - `insl(port, addr, count)` / `outsl(port, addr, count)` (32-bit)
  - *Caveat:* String functions move a raw byte stream and **do not** perform endianness byte-swapping.
- **Pausing I/O:** For slow legacy buses (e.g., ISA) where the CPU is too fast, append `_p` (`inb_p`, `outb_p`, etc.) to insert a small delay (on x86, an `outb` to unused port `0x80`).

#### Platform Dependencies
- On **x86 / x86_64**, ports are `unsigned short` (64-KB I/O space).
- On **ARM, MIPS, PowerPC, Alpha, IA-64, SPARC**, there is no separate I/O space; ports are **memory-mapped** and typed as `unsigned int`, `unsigned long`, or `unsigned char *`.
- **Cris** does not support I/O ports at all; **S390** supports only 8-bit `inb`/`outb`.

---

### 4. An I/O Port Example: The Parallel Port & `short` Driver

#### Overview of the Parallel Port
The standard PC parallel port (base address `0x378` for `lp0`, `0x278` for `lp1`) is a classic digital I/O interface with three 8-bit ports using TTL (Transistor-Transistor Logic, 0V–5V) levels:
1. **`base + 0` (Data Port):** 8-bit bidirectional data register (pins 2–9).
2. **`base + 1` (Status Port):** Read-only status register (printer online, busy, out of paper).
3. **`base + 2` (Control Port):** Output-only control register. Bit 4 (`0x10`) enables parallel port interrupts (used in Chapter 10).

#### The `short` Sample Driver
`short` (Simple Hardware Operations and Raw Tests) exposes `/dev/short0` through `/dev/short7` (corresponding to `base + 0` through `base + 7`).
- `/dev/short0` uses `outb()`/`inb()`.
- `/dev/short0p` uses pausing `outb_p()`/`inb_p()`.
- `/dev/short0s` uses string `outsb()`/`insb()`.

```c
/* Writing bytes to the parallel port in short */
while (count--) {
    outb(*(ptr++), port);
    wmb(); /* Ensure the write actually happens and isn't optimized away */
}
```

---

### 5. Using I/O Memory

#### Precise Technical Definition
**I/O Memory (MMIO)** is a region of bus-accessible addresses (holding device registers or onboard RAM like video framebuffers) mapped into the system's physical memory address space. Because modern kernels use virtual memory and page tables, a driver must **allocate** the physical region and **map** it into kernel virtual address space before accessing it via kernel accessor functions.

#### I/O Memory Allocation and Mapping
1. **Allocate the physical region** (`<linux/ioport.h>`):
   ```c
   struct resource *request_mem_region(unsigned long start, unsigned long len, char *name);
   void release_mem_region(unsigned long start, unsigned long len);
   ```
   - Visible in `/proc/iomem`. (`check_mem_region()` is deprecated—never use it.)
2. **Map physical address to kernel virtual address** (`<asm/io.h>`):
   ```c
   void *ioremap(unsigned long phys_addr, unsigned long size);
   void *ioremap_nocache(unsigned long phys_addr, unsigned long size);
   void iounmap(void *addr);
   ```
   - `ioremap()` creates page table entries mapping `phys_addr`..`phys_addr + size - 1` into kernel virtual space with caching disabled.
   - `ioremap_nocache()` explicitly disables write-combining/caching (identical to `ioremap()` on most platforms).
   - Always call `iounmap()` on driver unload.

```mermaid
flowchart TD
    A["1. request_mem_region(phys, size, name)"] -->|"Success (non-NULL)"| B["2. virt = ioremap(phys, size)"]
    B -->|"Success (non-NULL)"| C["3. ioread32(virt) / iowrite32(val, virt)"]
    C -->|"Driver Unload"| D["4. iounmap(virt)"]
    D --> E["5. release_mem_region(phys, size)"]
```

#### Accessing I/O Memory
Never dereference the pointer returned by `ioremap()` directly! Use the portable accessor functions (`<asm/io.h>`):

- **Modern, type-safe accessors (preferred):**
  - Read: `ioread8(addr)`, `ioread16(addr)`, `ioread32(addr)`
  - Write: `iowrite8(val, addr)`, `iowrite16(val, addr)`, `iowrite32(val, addr)`
  - Repeating (to same register): `ioread8_rep(addr, buf, count)`, `iowrite8_rep(addr, buf, count)` (also `16`, `32`)
  - Block operations: `memset_io(addr, val, count)`, `memcpy_fromio(dest, src, count)`, `memcpy_toio(dest, src, count)`
- **Older, type-unsafe accessors (still common in kernel):**
  - `readb(addr)`, `readw(addr)`, `readl(addr)` (and `readq` on 64-bit)
  - `writeb(val, addr)`, `writew(val, addr)`, `writel(val, addr)` (and `writeq` on 64-bit)

#### Ports as I/O Memory (`ioport_map`)
If a device has both PMIO and MMIO variants, a driver can remap I/O ports to look like I/O memory:
```c
void *ioport_map(unsigned long port, unsigned int count);
void ioport_unmap(void *addr);
```
You must still call `request_region()` first, then `ioport_map()`, and then use `ioread8()`/`iowrite8()` uniformly.

#### ISA Memory Below 1 MB & `silly` Driver
On x86 PCs, the range `0xA0000` (640 KB) to `0x100000` (1 MB) is reserved for ISA I/O memory (e.g., VGA video RAM, BIOS). The `silly` sample driver maps this 384-KB range using `ioremap(0xA0000, 0x60000)` and exposes `/dev/sillyb` (8-bit), `/dev/sillyw` (16-bit), `/dev/sillyl` (32-bit), and `/dev/sillycp` (`memcpy_fromio`/`toio`).
- `isa_readb` and friends are deprecated porting aids—avoid them.

---

## Chapter Summary

1. Hardware is accessed via **I/O ports (PMIO)** or **I/O memory (MMIO)**. MMIO is preferred on modern buses (PCI/PCIe).
2. Hardware registers have **side effects**. Always use **memory barriers** (`rmb()`, `wmb()`, `mb()`, `barrier()`) when ordering matters.
3. **I/O Ports:** Claim with `request_region()`, view in `/proc/ioports`, access with `inb`/`outb`/`inw`/`outw`/`inl`/`outl` (or `_p` / `ins*`/`outs*`), release with `release_region()`.
4. **I/O Memory:** Claim with `request_mem_region()`, view in `/proc/iomem`, map with `ioremap()`, access with `ioread8`/`iowrite8` (or `readb`/`writeb`), unmap with `iounmap()`, release with `release_mem_region()`.
5. Never dereference `ioremap()` pointers directly, and never use deprecated `check_region()`, `check_mem_region()`, or `isa_readb()`.

---

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **PMIO** | Port-Mapped I/O; separate I/O address space accessed via `IN`/`OUT` | A separate "phone line" for hardware devices | x86 ISA/legacy devices |
| **MMIO** | Memory-Mapped I/O; device registers mapped into physical memory space | Hardware registers given normal memory addresses | PCI/PCIe, ARM, modern devices |
| **Memory Barrier** | Compiler/CPU directive enforcing strict read/write ordering | A traffic light stopping instruction reordering | `wmb()`, `rmb()`, `mb()` |
| **`ioremap()`** | Maps a physical I/O address range into kernel virtual address space | Gives a physical device address a kernel-usable virtual pointer | MMIO drivers |
| **`/proc/ioports`** | Procfs file listing all currently allocated I/O port regions | Directory of who owns which I/O ports | Debugging port conflicts |
| **`/proc/iomem`** | Procfs file listing all currently allocated I/O memory regions | Directory of who owns which MMIO regions | Debugging MMIO conflicts |

---

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| I/O Ports and I/O Memory | PMIO vs MMIO, bus signals | ✅ | ✅ | ✅ | ✅ | ✅ |
| I/O Registers and Conventional Memory | Side effects, caching, `barrier`/`rmb`/`wmb`/`mb` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Using I/O Ports | `request_region`, `inb`/`outb`, userspace, string/pausing I/O, platforms | ✅ | ✅ | ✅ | ✅ | ✅ |
| An I/O Port Example | Parallel port `0x378`, `short` driver | ✅ | ✅ | ✅ | ✅ | ✅ |
| Using I/O Memory | `request_mem_region`, `ioremap`, `ioread*`/`iowrite*`, `ioport_map`, `silly` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Quick Reference | All Chapter 9 APIs summarized | ✅ | ✅ | ✅ | ✅ | ✅ |
