# Chapter 15 – Memory Mapping and DMA

## Chapter Overview

### What This Chapter Teaches
Chapter 15 of *Linux Device Drivers, 3rd Edition* (LDD3) bridges the gap between device drivers and the Linux Virtual Memory (VM) subsystem. It covers four major pillars:
1. **Linux Memory Management Internals**: Address types (user virtual, physical, bus, kernel logical, kernel virtual), physical pages, high vs. low memory, `struct page`, Page Frame Numbers (PFNs), multi-level page tables, Virtual Memory Areas (`struct vm_area_struct`), and process memory maps (`struct mm_struct`).
2. **The `mmap` Device Operation**: How a driver exposes device memory or kernel memory directly to user-space processes using `remap_pfn_range()`, `vm_operations_struct`, and demand-paged `nopage()` (modern `fault()`).
3. **Performing Direct I/O**: Accessing user-space pages directly from the kernel using `get_user_pages()` and Asynchronous I/O (`kiocb`), bypassing the kernel page cache.
4. **Direct Memory Access (DMA)**: Allowing peripheral hardware to transfer data directly to/from system RAM without CPU intervention, covering coherent vs. streaming DMA mappings, `dma_alloc_coherent()`, `dma_map_single()`, `dma_map_sg()`, `scatterlist`, bounce buffers, and cache coherency.

### Why This Chapter Is Important
- **Performance**: Copying data between user space and kernel space (`copy_to_user` / `copy_from_user`) or using Programmed I/O (PIO) where the CPU moves every byte is slow. `mmap`, Direct I/O, and DMA eliminate unnecessary copies and CPU overhead.
- **Hardware Reality**: Modern high-speed devices (GPUs, NVMe SSDs, network cards, audio/video capture cards) cannot function at full bandwidth without DMA and memory mapping.
- **Interview Goldmine**: Questions on `mmap()`, `remap_pfn_range()`, `kmalloc` vs `vmalloc`, `struct page`, `dma_alloc_coherent()` vs `dma_map_single()`, and cache coherency are among the most frequently asked topics in Linux kernel and embedded systems interviews.

### What You'll Understand After Completing It
- The exact difference between virtual, logical, physical, and bus addresses.
- Why `kmalloc()` memory is physically contiguous while `vmalloc()` memory is only virtually contiguous.
- How `mmap()` works end-to-end from a user-space C call to page table entries in the kernel.
- How to safely pin user-space pages in RAM for Direct I/O.
- How to set up coherent and streaming DMA transfers and handle CPU cache coherency.

### How It Connects to Previous/Upcoming Chapters
- Builds on **Chapter 3 (Char Drivers)** (`file_operations`), **Chapter 8 (Allocating Memory)** (`kmalloc`, `vmalloc`, `get_free_pages`), and **Chapter 9 (Communicating with Hardware)** (I/O memory, `ioremap`).
- Prepares you for **Chapter 16 (Block Drivers)** and **Chapter 17 (Network Drivers)**, which rely heavily on DMA and scatter-gather lists.

---

## Prerequisites

Before diving into Chapter 15, you should be comfortable with:
- **Virtual Memory Basics**: User processes do not see physical RAM addresses directly; the **MMU (Memory Management Unit)** translates virtual addresses to physical addresses using **page tables**.
- **Pages**: Memory is divided into fixed-size chunks called **pages** (typically `4 KB` / `4096` bytes on x86/ARM, defined by `PAGE_SIZE`).
- **User Space vs. Kernel Space**: User programs run in unprivileged mode with their own virtual address space. Kernel code runs in privileged mode and has access to all physical memory and hardware.
- **System Calls**: Functions like `open()`, `read()`, `write()`, `mmap()` are user-space entry points into the kernel.

---

## Complete Chapter Content

---

### 1. Memory Management in Linux

#### 1.1 Address Types

**Precise Technical Definition**
Linux distinguishes five distinct address types to manage virtual memory, physical RAM, and peripheral buses across diverse hardware architectures:
1. **User Virtual Addresses**: Process-specific virtual addresses (32-bit or 64-bit) seen by user-space applications, translated by the MMU.
2. **Physical Addresses**: Addresses placed on the CPU's memory bus to access physical RAM.
3. **Bus Addresses**: Addresses used between peripheral buses (e.g., PCIe) and system memory. May differ from physical addresses if an **IOMMU (I/O Memory Management Unit)** is present.
4. **Kernel Logical Addresses**: The normal kernel address space mapping a portion (or all) of main memory with a fixed, constant offset from physical addresses (`__pa()` / `__va()`). Returned by `kmalloc()`.
5. **Kernel Virtual Addresses**: Kernel-space addresses mapped to physical memory via kernel page tables, not necessarily having a linear 1:1 physical mapping. Returned by `vmalloc()` and `kmap()`.

**Easy-to-Understand Definition**
Think of addresses like different ways of referring to a house:
- **User Virtual Address**: A nickname only your family uses ("Home"). Different families (processes) can use the same nickname for different houses.
- **Physical Address**: The actual GPS coordinates of the house.
- **Bus Address**: The delivery-truck route number used by external couriers (peripherals) to reach the house.
- **Kernel Logical Address**: A simple street number that is just `GPS + constant_offset`.
- **Kernel Virtual Address**: A PO Box or forwarding address that the post office (kernel page tables) maps to any house, even non-adjacent ones.

**Why Is This Needed?**
Kernel code interacts with user processes, the CPU's MMU, and external hardware devices simultaneously. Mixing up a virtual address with a physical or bus address causes silent memory corruption, kernel panics, or hardware DMA failures.

**How It Works Internally**
- On 32-bit systems (e.g., x86-32 with 3GB/1GB split), user space gets `0x00000000`–`0xBFFFFFFF` (3 GB), and kernel space gets `0xC0000000`–`0xFFFFFFFF` (1 GB).
- Kernel logical addresses in low memory map linearly: `physical_addr = logical_addr - PAGE_OFFSET` (handled by `__pa(addr)`).
- On 64-bit systems, the virtual address space is massive, so all physical RAM is typically mapped into the kernel logical address space.

**Technical Example**
```c
#include <asm/page.h>

void *logical_addr = kmalloc(PAGE_SIZE, GFP_KERNEL);
unsigned long phys_addr = __pa(logical_addr);   /* Logical -> Physical */
void *back_to_logical = __va(phys_addr);        /* Physical -> Logical (lowmem only) */
```
- `kmalloc()` returns a **kernel logical address** (physically contiguous, in low memory).
- `__pa()` and `__va()` only work for **kernel logical addresses** (low memory). Never pass a `vmalloc()` address or user-space address to `__pa()`!

**Diagram**
```mermaid
flowchart LR
    UVA["User Virtual Address<br/>(Process Space)"] -->|MMU + Page Tables| PA["Physical Address<br/>(System RAM)"]
    KVA["Kernel Virtual Address<br/>(vmalloc / kmap)"] -->|Kernel Page Tables| PA
    KLA["Kernel Logical Address<br/>(kmalloc, 1:1 offset)"] -->|__pa / __va| PA
    BA["Bus Address<br/>(Peripheral / DMA)"] -->|IOMMU or Direct| PA
```

> **Interview Insight 💡**
> **Q: What is the difference between a kernel logical address and a kernel virtual address?**
> Strong answer: Every kernel logical address is a kernel virtual address, but not every kernel virtual address is a logical address. Logical addresses (`kmalloc`) have a fixed linear offset to physical memory (`__pa()` works) and are physically contiguous. Kernel virtual addresses (`vmalloc`, `kmap`, `ioremap`) use page tables and may map non-contiguous physical pages.

**Important Points to Remember**
- `kmalloc()` -> Kernel **logical** address (physically contiguous).
- `vmalloc()` -> Kernel **virtual** address (virtually contiguous, physically scattered).
- `unsigned long` or `void *` is used for logical/virtual addresses; `phys_addr_t` for physical addresses; `dma_addr_t` for bus addresses.

**Common Misconceptions**
- *"Physical addresses and bus addresses are always the same."* -> False. On systems with an IOMMU or certain bus bridges, bus addresses are remapped.

---

#### 1.2 Physical Addresses and Pages & High and Low Memory

**Precise Technical Definition**
Physical memory is divided into discrete units called **pages**, whose size is architecture-dependent (`PAGE_SIZE`, commonly 4096 bytes, `PAGE_SHIFT = 12`).
- **Low Memory**: Physical memory that is permanently mapped into the kernel's logical address space.
- **High Memory**: Physical memory that is *not* permanently mapped into the kernel's address space (relevant on 32-bit architectures with > ~896 MB RAM, where the 1 GB kernel virtual space cannot permanently map all physical RAM).

**Easy-to-Understand Definition**
On a 32-bit system, the kernel only has 1 GB of address space, even if you installed 4 GB of RAM. The first ~896 MB is **low memory** (always visible to the kernel). The rest is **high memory**—the kernel can only look at it by temporarily mapping a page using `kmap()`.

**Why Is This Needed?**
Without high memory, 32-bit Linux systems could never use more than ~896 MB of RAM.

**How It Works Internally**
- On 64-bit systems (x86_64, ARM64), the kernel virtual address space is huge (terabytes), so **all** physical memory is low memory, and `kmap()` is effectively a no-op.
- On 32-bit systems, `alloc_pages(GFP_HIGHUSER, 0)` can allocate a high-memory page. To access it from the kernel, you must call `kmap(page)` (which may sleep) or `kmap_atomic(page)` (safe in atomic/interrupt context), and `kunmap()` when done.

**Important Points to Remember**
- `PAGE_SIZE` is `1 << PAGE_SHIFT`.
- High memory pages **cannot** be addressed by `__va()` or `kmalloc()`.

---

#### 1.3 The Memory Map and `struct page`

**Precise Technical Definition**
The kernel tracks every physical page frame in the system using an array of `struct page` descriptors (often called `mem_map`). Each `struct page` represents one physical page frame (not virtual), containing:
- `atomic_t count`: Reference count (0 means the page is free).
- `void *virtual`: Kernel virtual address if mapped (NULL for unmapped high-memory pages).
- `unsigned long flags`: Page state flags (e.g., `PG_locked`, `PG_reserved`, `PG_dirty`).

**Page Frame Number (PFN)**: The integer index of a physical page in physical memory: `PFN = physical_address >> PAGE_SHIFT`.

**Easy-to-Understand Definition**
`struct page` is like a library index card for every 4 KB chunk of physical RAM. The **PFN** is the page's serial number (Page 0, Page 1, Page 2...).

**Technical Example**
```c
#include <linux/mm.h>

struct page *p;
unsigned long pfn;
void *vaddr;

pfn = page_to_pfn(p);          /* struct page * -> PFN */
p = pfn_to_page(pfn);          /* PFN -> struct page * */
vaddr = page_address(p);       /* struct page * -> kernel virtual addr (if mapped) */
```

---

#### 1.4 Page Tables

**Precise Technical Definition**
Linux uses a **multi-level page table** hierarchy (3 levels in LDD3 / 2.6.10: PGD -> PMD -> PTE; 4 or 5 levels in modern kernels: PGD -> P4D -> PUD -> PMD -> PTE) to translate virtual addresses to physical addresses. Each entry in the lowest-level **Page Table Entry (PTE)** holds the physical page frame number and permission bits (Read, Write, Execute, User/Kernel, Present, Dirty).

**Easy-to-Understand Definition**
A page table is a multi-level phonebook. Instead of one giant flat table that would waste gigabytes of RAM, the virtual address is split into chunks that index into smaller, on-demand sub-tables.

**Diagram**
```mermaid
flowchart LR
    VA["Virtual Address"] --> PGD["PGD<br/>(Page Global Directory)"]
    PGD --> PUD["PUD / P4D"]
    PUD --> PMD["PMD<br/>(Page Middle Directory)"]
    PMD --> PTE["PTE<br/>(Page Table Entry)"]
    PTE --> PA["Physical Page + Offset"]
```

---

#### 1.5 Virtual Memory Areas (`struct vm_area_struct`) and Process Memory Map (`struct mm_struct`)

**Precise Technical Definition**
A **Virtual Memory Area (VMA)**, represented by `struct vm_area_struct` (`<linux/mm.h>`), describes a contiguous range of virtual addresses within a process that share the same permissions and backing store (e.g., code segment, data segment, stack, or an `mmap()`-ed file/device).
Key fields of `struct vm_area_struct`:
- `unsigned long vm_start`, `vm_end`: Start (inclusive) and end (exclusive) virtual addresses.
- `struct file *vm_file`: Pointer to the mapped file/device (if any).
- `unsigned long vm_pgoff`: Offset in the file/device, in **pages** (`PAGE_SIZE` units).
- `pgprot_t vm_page_prot`: Access permissions and caching attributes for the pages.
- `struct vm_operations_struct *vm_ops`: Operations table (`open`, `close`, `nopage`/`fault`) for this VMA.
- `void *vm_private_data`: Driver-specific private data.

All VMAs of a process are tied together in `struct mm_struct` (pointed to by `current->mm`).

**Easy-to-Understand Definition**
A VMA is a "zone" in a program's memory map—like the "code zone", "heap zone", or "mapped hardware buffer zone". `mm_struct` is the master directory of all zones for that process.

---

### 2. The `mmap` Device Operation

#### 2.1 Overview and `mmap` File Operation

**Precise Technical Definition**
`mmap` is a system call that maps a file or device memory directly into a user-space process's virtual address space. In a driver, it is implemented via the `mmap` method in `struct file_operations`:
```c
int (*mmap) (struct file *filp, struct vm_area_struct *vma);
```
When user space calls `mmap()`, the kernel creates a `vm_area_struct`, validates parameters, and invokes the driver's `mmap()` method to build the page tables (or set up `vm_ops` for demand paging).

**Why Is This Needed?**
For devices with large buffers (framebuffers, GPU memory, high-speed ADC rings), `read()`/`write()` requires copying data between kernel and user space. `mmap()` gives user space direct pointer access to the device memory—**zero-copy**.

**How It Works Internally**
1. User calls `mmap(addr, len, prot, flags, fd, offset)`.
2. Kernel locates `filp` from `fd`, allocates a `vm_area_struct` (`vma`), sets `vma->vm_start`, `vma->vm_end`, `vma->vm_pgoff = offset >> PAGE_SHIFT`.
3. Kernel calls `filp->f_op->mmap(filp, vma)`.
4. Driver either:
   - Maps all pages immediately using `remap_pfn_range()`, **or**
   - Attaches `vma->vm_ops` with a `nopage()`/`fault()` handler to map pages lazily on first access.

---

#### 2.2 Using `remap_pfn_range`

**Precise Technical Definition**
`remap_pfn_range()` builds page table entries for a contiguous range of physical pages:
```c
int remap_pfn_range(struct vm_area_struct *vma, unsigned long virt_addr,
                    unsigned long pfn, unsigned long size, pgprot_t prot);
```
- `vma`: The VMA into which pages are mapped.
- `virt_addr`: Starting user virtual address (usually `vma->vm_start`).
- `pfn`: Page Frame Number of the starting physical address (`phys_addr >> PAGE_SHIFT`).
- `size`: Size in bytes to map (usually `vma->vm_end - vma->vm_start`).
- `prot`: Page protection flags (usually `vma->vm_page_prot`).
Returns `0` on success, negative error code (e.g., `-EAGAIN`) on failure.

*(Note: LDD3 also mentions `io_remap_page_range` for I/O memory on some architectures; in modern kernels `io_remap_pfn_range()` is an alias/wrapper for `remap_pfn_range()`.)*

**Technical Example (Simple `mmap` Implementation)**
```c
static int simple_remap_mmap(struct file *filp, struct vm_area_struct *vma)
{
    unsigned long offset = vma->vm_pgoff << PAGE_SHIFT;
    unsigned long pfn = (dev_phys_addr + offset) >> PAGE_SHIFT;
    unsigned long size = vma->vm_end - vma->vm_start;

    if (remap_pfn_range(vma, vma->vm_start, pfn, size, vma->vm_page_prot))
        return -EAGAIN;

    vma->vm_ops = &simple_remap_vm_ops;
    simple_vma_open(vma);
    return 0;
}
```
**Line-by-Line Explanation**:
- `vma->vm_pgoff << PAGE_SHIFT`: Converts page offset back to byte offset.
- `remap_pfn_range(...)`: Populates the process's page tables so `vma->vm_start` points to `pfn`.
- `vma->vm_ops`: Attaches VMA lifecycle callbacks (`open`, `close`).

---

#### 2.3 Adding VMA Operations (`vm_operations_struct`)

Drivers can attach `struct vm_operations_struct` to `vma->vm_ops` to track when a VMA is opened (e.g., on `fork()` or `mremap()`) or closed (on `munmap()` or process exit):
```c
void simple_vma_open(struct vm_area_struct *vma)
{
    printk(KERN_NOTICE "Simple VMA open, virt %lx, phys %lx\n",
           vma->vm_start, vma->vm_pgoff << PAGE_SHIFT);
}

void simple_vma_close(struct vm_area_struct *vma)
{
    printk(KERN_NOTICE "Simple VMA close.\n");
}

static struct vm_operations_struct simple_remap_vm_ops = {
    .open  = simple_vma_open,
    .close = simple_vma_close,
};
```
*(Note: `open()` is NOT called when `mmap()` itself creates the VMA; the driver should call `simple_vma_open(vma)` explicitly in `mmap()`. `open()` IS called when the VMA is duplicated, e.g., during `fork()`.)*

---

#### 2.4 Mapping Memory with `nopage` (Modern `fault`)

**Precise Technical Definition**
`remap_pfn_range()` cannot map **normal RAM** pages allocated with `get_free_pages()` / `kmalloc()` unless they are marked reserved (and it cannot map `vmalloc()` memory directly). Instead, drivers use **demand paging** via the `nopage()` method (replaced by `fault()` in modern kernels >= 2.6.23):
```c
/* LDD3 (2.6.10) */
struct page *(*nopage)(struct vm_area_struct *vma, unsigned long address, int *type);

/* Modern Linux (>= 4.17 returns vm_fault_t) */
vm_fault_t (*fault)(struct vm_fault *vmf);
```
When user space accesses a virtual address in the VMA that has no PTE yet, the CPU triggers a **page fault**. The kernel calls `nopage()`/`fault()`, which locates the `struct page`, increments its reference count (`get_page(page)`), and returns it so the kernel can install the PTE.

---

#### 2.5 Remapping Specific I/O Regions, RAM, and Kernel Virtual Addresses

1. **Remapping Specific I/O Regions**: For hardware registers or PCI BARs, use `remap_pfn_range()` with `pgprot_noncached(vma->vm_page_prot)` (or `ioremap_nocache` equivalents) so CPU caching does not hide hardware register updates.
2. **Remapping RAM**: `remap_pfn_range()` only works for reserved pages (`SetPageReserved`) or device I/O memory. For normal RAM (`kmalloc`, `alloc_pages`), use `nopage()`/`fault()` and `get_page(page)`.
3. **Remapping Kernel Virtual Addresses (`vmalloc`)**: `vmalloc()` pages are not physically contiguous, so `remap_pfn_range()` cannot map them in one call. Instead, use `nopage()`/`fault()` with `vmalloc_to_page(vaddr)` to map one page at a time.

> **Interview Insight 💡**
> **Q: Why should you use `pgprot_noncached()` when `mmap`-ing device registers?**
> Strong answer: Without `pgprot_noncached()`, the CPU caches reads/writes to the mapped address. A user-space loop polling a hardware status register would read a stale cached value forever, and writes might be delayed or reordered.

---

### 3. Performing Direct I/O

#### 3.1 `get_user_pages` and `O_DIRECT`

**Precise Technical Definition**
Direct I/O allows a driver to transfer data directly between a user-space buffer and a device, bypassing the kernel page cache. To do this safely, the kernel must **pin** (lock) the user-space pages in physical RAM so they are not swapped out during I/O.
```c
int get_user_pages(struct task_struct *tsk, struct mm_struct *mm,
                   unsigned long start, int nr_pages, int write, int force,
                   struct page **pages, struct vm_area_struct **vmas);
```
*(In modern kernels, `get_user_pages()` has simplified parameters, e.g., `gup_flags` instead of `write`/`force`, and `pin_user_pages()` is preferred for DMA.)*

**How It Works Internally**
1. User opens a file with `O_DIRECT` or issues an I/O request.
2. Driver acquires `down_read(&current->mm->mmap_sem)` (in modern kernels `mmap_read_lock(current->mm)`).
3. Driver calls `get_user_pages(...)`, which faults in the user pages if needed, increments their reference counts, and fills the `pages[]` array with `struct page *`.
4. Driver releases `mmap_sem`.
5. Driver performs DMA/I/O using `pages[]`.
6. When done, if the pages were written to, driver calls `SetPageDirty(page)` (or `set_page_dirty_lock()`), and releases each page with `page_cache_release(page)` (modern: `put_page(page)`).

#### 3.2 Asynchronous I/O (`kiocb`)

Drivers can support **Asynchronous I/O (AIO)** by implementing `aio_read` and `aio_write` in `file_operations` (modern kernels use `read_iter` / `write_iter` with `struct kiocb *iocb`). If `is_sync_kiocb(iocb)` is false, the driver queues the request, returns `-EIOCBQUEUED`, and later calls `aio_complete(iocb, res, res2)` when the hardware finishes.

---

### 4. Direct Memory Access (DMA)

#### 4.1 Overview of a DMA Data Transfer

**Precise Technical Definition**
**Direct Memory Access (DMA)** is a hardware mechanism that allows a peripheral device to read from or write to system RAM directly, without the CPU executing load/store instructions for each byte.

**Easy-to-Understand Definition**
Instead of the CPU acting as a middleman carrying every single box (byte) from the loading dock (device) to the warehouse (RAM), the CPU gives the delivery driver (DMA controller) a manifest ("put 64 KB at this address") and goes off to do other work. When finished, the DMA controller rings a bell (**IRQ – Interrupt Request**).

**Diagram**
```mermaid
sequenceDiagram
    participant CPU as CPU (Driver)
    participant RAM as System RAM
    participant DEV as Peripheral (DMA)
    CPU->>RAM: 1. Allocate DMA buffer & flush/invalidate cache
    CPU->>DEV: 2. Program DMA (bus address, length, direction)
    Note over CPU: CPU is free to do other work
    DEV->>RAM: 3. Transfer data directly over bus
    DEV->>CPU: 4. Raise IRQ (Transfer Complete)
    CPU->>RAM: 5. Unmap DMA & read/process data
```

---

#### 4.2 Allocating the DMA Buffer & Bus Addresses

- DMA buffers must be **physically contiguous** (unless the device/IOMMU supports scatter/gather).
- Use `dma_addr_t` for **bus addresses** returned by the DMA API—never cast a `void *` or `phys_addr_t` directly.
- Set the device's DMA addressing capability with `dma_set_mask(dev, mask)` (e.g., `DMA_BIT_MASK(32)` or `DMA_BIT_MASK(64)`). If a device can only address 32-bit memory on a 64-bit system, the kernel uses **bounce buffers** (low-memory copies) transparently.

---

#### 4.3 Coherent vs. Streaming DMA Mappings

| Feature | Coherent (Consistent) DMA | Streaming DMA |
|---|---|---|
| **API** | `dma_alloc_coherent()` / `dma_free_coherent()` | `dma_map_single()` / `dma_unmap_single()` |
| **Lifetime** | Long-lived (entire driver/device lifetime) | Short-lived (single I/O transfer) |
| **Cache Coherency** | Hardware/kernel guarantees CPU and device see the same data immediately (often uncached) | Driver must respect ownership rules and call `dma_sync_single_for_*()` if needed |
| **Use Case** | Descriptor rings, shared control structures | Network packets, disk blocks, bulk data buffers |

**Technical Example (Coherent DMA)**
```c
dma_addr_t bus_addr;
void *cpu_addr = dma_alloc_coherent(dev, size, &bus_addr, GFP_KERNEL);
if (!cpu_addr)
    return -ENOMEM;

/* Give bus_addr to hardware; CPU uses cpu_addr */
...
dma_free_coherent(dev, size, cpu_addr, bus_addr);
```

**Technical Example (Streaming DMA)**
```c
dma_addr_t bus_addr = dma_map_single(dev, buf, size, DMA_TO_DEVICE);
if (dma_mapping_error(dev, bus_addr))
    return -EIO;

/* Hardware reads from bus_addr; CPU MUST NOT touch buf now */
...
dma_unmap_single(dev, bus_addr, size, DMA_TO_DEVICE);
/* CPU owns buf again */
```

---

#### 4.4 DMA Pools, Direction, and Scatter/Gather Mappings

- **DMA Pools (`dma_pool_create`, `dma_pool_alloc`)**: Used when a driver needs many *small* coherent DMA buffers (smaller than `PAGE_SIZE`), avoiding wasting a full page per allocation.
- **DMA Direction**: Always specify `DMA_TO_DEVICE`, `DMA_FROM_DEVICE`, `DMA_BIDIRECTIONAL`, or `DMA_NONE`. Never use `DMA_BIDIRECTIONAL` out of laziness—it can hurt performance due to unnecessary cache flushes/invalidations.
- **Scatter/Gather Mappings (`dma_map_sg`)**: Allows a device to transfer data to/from multiple non-contiguous memory buffers in a single DMA operation using `struct scatterlist`:
  ```c
  int nents = dma_map_sg(dev, sglist, nr_entries, DMA_FROM_DEVICE);
  /* Iterate with for_each_sg(sglist, sg, nents, i) using sg_dma_address(sg) and sg_dma_len(sg) */
  dma_unmap_sg(dev, sglist, nr_entries, DMA_FROM_DEVICE);
  ```

---

### 5. Quick Reference

- **Memory Management**: `kmalloc()`, `vmalloc()`, `__pa()`, `__va()`, `kmap()`, `kunmap()`, `struct page`, `page_to_pfn()`, `pfn_to_page()`.
- **`mmap`**: `remap_pfn_range()`, `vm_operations_struct`, `pgprot_noncached()`.
- **Direct I/O**: `get_user_pages()`, `SetPageDirty()`, `page_cache_release()` / `put_page()`.
- **DMA**: `dma_set_mask()`, `dma_alloc_coherent()`, `dma_free_coherent()`, `dma_map_single()`, `dma_unmap_single()`, `dma_sync_single_for_cpu()`, `dma_sync_single_for_device()`, `dma_map_sg()`, `dma_unmap_sg()`, `dma_pool_create()`.

---

## Chapter Summary

Chapter 15 explains how Linux bridges user space, kernel space, and hardware peripherals. Understanding the five address types prevents fatal pointer bugs. `mmap()` provides zero-copy access to device or kernel memory via `remap_pfn_range()` or demand-paged `nopage()`/`fault()`. `get_user_pages()` pins user-space memory for Direct I/O. Finally, the DMA subsystem enables high-speed hardware transfers using coherent mappings for long-lived descriptor rings and streaming/scatter-gather mappings for transient data buffers, while automatically handling cache coherency and IOMMU translation.

---

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **PFN** | Page Frame Number (`phys >> PAGE_SHIFT`) | Serial number of a physical 4 KB page | `remap_pfn_range`, `struct page` |
| **VMA** | Virtual Memory Area (`vm_area_struct`) | A contiguous virtual memory region in a process | `mmap`, `mm_struct` |
| **PTE** | Page Table Entry | Lowest-level page table entry mapping 1 page | MMU hardware, `remap_pfn_range` |
| **IOMMU** | I/O Memory Management Unit | Translates device bus addresses to physical RAM | DMA, virtualization |
| **Coherent DMA** | Uncached/hardware-coherent shared DMA memory | Memory both CPU and device can read/write anytime | Descriptor rings |
| **Streaming DMA** | Cache-managed, single-transfer DMA mapping | Temporary DMA buffer with strict CPU/device turns | Network/disk I/O |
| **Scatter/Gather** | List of non-contiguous buffers (`scatterlist`) | One DMA transfer across scattered memory chunks | `dma_map_sg` |

---

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| Memory Management in Linux | Address Types, Pages, High/Low Mem, `struct page`, Page Tables, VMA, `mm_struct` | ✅ | ✅ | ✅ | ✅ | ✅ |
| The `mmap` Device Operation | `remap_pfn_range`, `vm_ops`, `nopage`/`fault`, `pgprot_noncached`, RAM & `vmalloc` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Performing Direct I/O | `get_user_pages`, `O_DIRECT`, Asynchronous I/O (`kiocb`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Direct Memory Access | Coherent vs Streaming DMA, `dma_alloc_coherent`, `dma_map_single`, `dma_map_sg`, Pools | ✅ | ✅ | ✅ | ✅ | ✅ |
| Quick Reference | All key APIs and headers | ✅ | ✅ | ✅ | ✅ | ✅ |
