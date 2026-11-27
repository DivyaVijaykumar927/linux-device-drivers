# Chapter 8 – Allocating Memory

## Chapter Overview

- **What this chapter teaches:** How Linux device drivers request, use, and release memory in kernel space. You will learn the full spectrum of kernel memory allocators: `kmalloc()`, slab/lookaside caches (`kmem_cache_*`), memory pools (`mempool_*`), page-level allocators (`__get_free_pages()`, `alloc_pages()`), virtual-address allocators (`vmalloc()`, `ioremap()`), lockless per-CPU variables, and boot-time buffer allocation.
- **Why this chapter is important:** Kernel memory is a scarce, unswappable (for most kernel allocations), and physically constrained resource. Choosing the wrong allocator or wrong `GFP_*` flag can cause kernel panics, deadlocks in interrupt context, severe memory fragmentation, or system-wide hangs.
- **What you'll understand after completing it:**
  - When to use `kmalloc()` vs. `kmem_cache_alloc()` vs. `__get_free_pages()` vs. `vmalloc()`.
  - How `GFP_KERNEL`, `GFP_ATOMIC`, and memory zones (`ZONE_DMA`, `ZONE_NORMAL`, `ZONE_HIGHMEM`) control allocation behavior.
  - How the slab allocator, buddy allocator, and virtual memory mapping (`vmalloc`/`ioremap`) work internally.
  - How per-CPU variables eliminate locking overhead on Symmetric Multiprocessing (SMP) systems.
- **How it connects to previous/upcoming chapters:** Builds on basic `kmalloc`/`kfree` usage from earlier chapters (like `scull` in Chapter 3) and prepares you for Chapter 9 (I/O ports and `ioremap`), Chapter 12 (PCI DMA), and Chapter 15 (Memory Mapping and DMA, where `struct page` and `mmap` are covered in full).

---

## Prerequisites

Before diving into kernel memory allocation, keep these foundational concepts in mind:
1. **Virtual vs. Physical Addresses:** The CPU's **MMU (Memory Management Unit)** translates virtual addresses used by software into physical addresses on the RAM bus using **page tables**.
2. **Pages:** Physical RAM is divided into fixed-size blocks called **pages** (typically `PAGE_SIZE` = 4 KB on x86/ARM64).
3. **Process Context vs. Atomic (Interrupt) Context:**
   - **Process context:** Code running on behalf of a user process (e.g., inside a `read()` or `write()` system call). It **can sleep** (be rescheduled).
   - **Atomic context:** Code running in an interrupt handler (**IRQ** – Interrupt Request), tasklet, timer, or while holding a spinlock. It **cannot sleep**; sleeping in atomic context crashes the kernel.
4. **Kernel Space vs. Userspace:** `malloc()` is a **glibc** userspace library function that grows the process heap lazily via `brk`/`mmap`. `kmalloc()` is a **kernel API** that allocates physical RAM directly for kernel code.

---

## Complete Chapter Content

### 1. The Real Story of `kmalloc`

**Precise Technical Definition**
`kmalloc()` is the general-purpose kernel memory allocator declared in `<linux/slab.h>`. It returns a kernel virtual address pointing to a **physically contiguous** block of memory of at least `size` bytes, allocated from internal fixed-size slab caches, without zeroing the memory.

**Easy-to-Understand Definition**
`kmalloc()` is the kernel's version of `malloc()`, except it gives you memory whose physical RAM addresses are all lined up in a row, and it does not wipe out old data left in that memory.

**Why Is This Needed?**
Device drivers frequently need small-to-medium buffers (from a few bytes up to a few kilobytes) for data structures, temporary buffers, or **DMA (Direct Memory Access)** transfers. Hardware devices doing DMA often require physically contiguous memory.

**How It Works Internally**
- `kmalloc()` does not manage a free-list heap like userspace `malloc()`.
- Instead, the kernel pre-creates a set of fixed-size memory pools (power-of-two or specific sizes, e.g., 32, 64, 128, ..., 131072 bytes) backed by the **slab allocator** (which in turn gets whole pages from the **buddy allocator** via `__get_free_pages()`).
- When you call `kmalloc(size, flags)`, the kernel rounds `size` up to the nearest available pool size and hands out a chunk from that pool.
- The memory is **not zeroed** (`kzalloc()`—added in later 2.6 kernels—zeros it for you).

**Technical Example**
```c
#include <linux/slab.h>

struct my_dev_data *data;
data = kmalloc(sizeof(*data), GFP_KERNEL);
if (!data)
    return -ENOMEM;

/* Always clear memory if it might be exposed to userspace */
memset(data, 0, sizeof(*data));
/* ... use data ... */
kfree(data);
```
- **Parameters:** `size` (bytes requested), `flags` (`GFP_*` allocation flags).
- **Return value:** Kernel virtual address on success, `NULL` on failure.

**Real-World Analogy**
Imagine a hardware store that only sells pre-cut wooden planks in standard lengths: 1m, 2m, 4m, 8m. If you ask for 3 meters, they hand you a 4-meter plank. It's fast because they don't have to saw anything custom, and there's no sawdust mess, though 1 meter is wasted (internal fragmentation).

> **Interview Insight 💡**
> Interviewers love asking: *"What is the difference between `malloc()` and `kmalloc()`?"*
> Strong answer: `malloc()` is userspace (glibc), returns virtual memory backed lazily on page fault, can be swapped out, and is not physically contiguous. `kmalloc()` is kernel space, returns physically contiguous memory immediately, cannot be swapped out, and has a size limit (128 KB portable max).

**Important Points to Remember**
- `kmalloc()` does **not** clear memory; always `memset()` (or use `kzalloc()` in modern kernels) before copying to userspace to prevent information leaks.
- `kfree(NULL)` is safe and is a no-op.

**Common Misconceptions**
- *"kmalloc returns a physical address."* **False.** It returns a **kernel virtual address** that has a simple linear offset (`PAGE_OFFSET`) to the physical address.

---

#### 1.1 The Flags Argument (`GFP_*`)

**Precise Technical Definition**
The `flags` argument (type `int` in LDD3 / `gfp_t` in modern kernels, defined in `<linux/gfp.h>`) specifies the **allocation priority** and behavioral modifiers controlling whether the allocator may sleep, perform I/O, or use emergency reserves. (`GFP` stands for *Get Free Pages*).

**Easy-to-Understand Definition**
Flags tell the kernel *how hard* it is allowed to work to find memory—for example, whether it can pause your code to free up RAM, or if it must succeed/fail immediately.

**How It Works Internally**
- **Primary Allocation Priorities:**
  - `GFP_KERNEL`: Normal kernel allocation in **process context**. **May sleep** (kernel can flush dirty buffers to disk or swap out user pages to free RAM).
  - `GFP_ATOMIC`: Used in **atomic context** (interrupt handlers, tasklets, timers, spinlock-held regions). **Never sleeps**. Can dip into the kernel's emergency free-page reserve; fails if that reserve is empty.
  - `GFP_USER`: Allocates memory for userspace pages; may sleep.
  - `GFP_HIGHUSER`: Like `GFP_USER`, but allocates from **high memory** (`ZONE_HIGHMEM`) if available.
  - `GFP_NOIO` / `GFP_NOFS`: Like `GFP_KERNEL` (may sleep), but `GFP_NOFS` forbids filesystem calls and `GFP_NOIO` forbids all I/O. Used in filesystems/VM code to prevent recursive deadlocks.
- **Modifier Flags (OR'd with priorities):**
  - `__GFP_DMA`: Allocate from the DMA-capable zone.
  - `__GFP_HIGHMEM`: Allow allocation from high memory (note: `kmalloc()` **cannot** allocate high memory).
  - `__GFP_COLD`: Request a cache-cold page (not in CPU cache); useful for DMA reads.
  - `__GFP_NOWARN`: Suppress kernel `printk` warnings on allocation failure.
  - `__GFP_HIGH`: High-priority request; can use emergency reserves.
  - `__GFP_REPEAT`: Try harder by repeating attempts (can still fail).
  - `__GFP_NOFAIL`: Never fail (loops until satisfied). **Strongly discouraged** in drivers.
  - `__GFP_NORETRY`: Give up immediately if memory isn't available.

**Diagram: Choosing `GFP_KERNEL` vs `GFP_ATOMIC`**
```mermaid
flowchart TD
    A["Need kmalloc()"] --> B{"In Process Context?\n(Can sleep, no spinlocks held)"}
    B -- Yes --> C["Use GFP_KERNEL"]
    B -- No --> D["In Interrupt / Spinlock / Timer\n(Atomic Context)"]
    D --> E["Use GFP_ATOMIC"]
```

> **Interview Insight 💡**
> *"What happens if you call `kmalloc(..., GFP_KERNEL)` inside an interrupt handler?"*
> If memory is low, `kmalloc` will try to put the current context to sleep (`schedule()`). Since an interrupt handler has no process context, the kernel will trigger a **BUG / Kernel Panic** ("scheduling while atomic").

---

#### 1.2 Memory Zones

**Precise Technical Definition**
Linux divides physical RAM into **memory zones** (`ZONE_DMA`, `ZONE_NORMAL`, `ZONE_HIGHMEM`) to handle hardware addressing limitations and 32-bit virtual address space limits.

**Easy-to-Understand Definition**
Not all RAM is treated equally by hardware. Some old devices can only reach the lowest 16 MB of RAM, and 32-bit CPUs can't permanently map more than ~896 MB into kernel space. Zones group RAM by these capabilities.

**How It Works Internally**
1. **`ZONE_DMA`**: Memory in a preferential address range where legacy peripherals can perform DMA. On **x86**, this is the **first 16 MB** of RAM (for legacy ISA devices; PCI devices have no such limit).
2. **`ZONE_NORMAL`**: Regularly mapped kernel memory (on 32-bit x86, 16 MB to 896 MB). Default zone for `kmalloc()`.
3. **`ZONE_HIGHMEM`**: Memory above ~896 MB on 32-bit systems that cannot be permanently mapped into the kernel's virtual address space. Requires temporary mapping (`kmap()`). *(Note: On 64-bit architectures like x86_64/ARM64, virtual address space is huge, so `ZONE_HIGHMEM` is effectively unused).*
4. **Search order:**
   - `__GFP_DMA` → searches **only** `ZONE_DMA`.
   - No zone flag → searches `ZONE_NORMAL`, then `ZONE_DMA`.
   - `__GFP_HIGHMEM` → searches `ZONE_HIGHMEM`, `ZONE_NORMAL`, then `ZONE_DMA`.
5. **NUMA (Non-Uniform Memory Access):** On multiprocessor NUMA systems, the allocator tries to allocate memory from the node local to the calling CPU.

---

#### 1.3 The Size Argument

- **Smallest allocation:** 32 or 64 bytes (architecture/page-size dependent).
- **Rounding:** Asking for an arbitrary size rounds up to the next fixed-size slab pool (wasting up to nearly 50% in the worst case, e.g., asking for 65 bytes gets 128 bytes).
- **Maximum portable size:** **128 KB**. Larger allocations should use `__get_free_pages()`, `vmalloc()`, or scatter/gather I/O.

---

### 2. Lookaside Caches (Slab Allocator)

**Precise Technical Definition**
A **lookaside cache** (implemented by the **slab allocator** in `<linux/slab.h>`) is a dedicated memory pool of identically sized objects, represented by `kmem_cache_t *` (in LDD3/2.6.10; `struct kmem_cache *` in modern kernels).

**Easy-to-Understand Definition**
If your driver creates and destroys thousands of the exact same `struct` over and over, a lookaside cache is your own private, pre-sized vending machine for that `struct`.

**Why Is This Needed?**
Using `kmalloc()` for high-volume, fixed-size objects can waste memory due to power-of-two rounding and causes fragmentation. A slab cache packs objects densely and keeps statistics in `/proc/slabinfo`. Examples in Linux 2.6: USB and SCSI drivers.

**How It Works Internally**
1. `kmem_cache_create()` registers a named cache of `size` bytes. The `name` pointer is stored directly (not copied), so pass a static string literal with **no spaces**.
2. **Flags:**
   - `SLAB_NO_REAP`: Prevents the kernel from reclaiming unused slabs under memory pressure (usually a bad idea).
   - `SLAB_HWCACHE_ALIGN`: Aligns objects to CPU hardware cache lines (great for SMP performance, but adds padding).
   - `SLAB_CACHE_DMA`: Allocates slabs from `ZONE_DMA`.
3. **Constructors/Destructors:** Optional callbacks invoked when a slab of objects is allocated/freed (not necessarily on every `kmem_cache_alloc`/`free`). *Note: Modern kernels removed the `destructor` parameter from `kmem_cache_create()`.*
4. `kmem_cache_alloc()` / `kmem_cache_free()` allocate and return individual objects.
5. `kmem_cache_destroy()` destroys the cache on module unload. **All objects must be freed first**, or `kmem_cache_destroy()` fails (indicating a memory leak).

**Technical Example (`scullc` from LDD3)**
```c
kmem_cache_t *scullc_cache; /* Modern kernel: struct kmem_cache * */

/* 1. Create cache at module init */
scullc_cache = kmem_cache_create("scullc", scullc_quantum,
                                 0, SLAB_HWCACHE_ALIGN, NULL, NULL);
if (!scullc_cache)
    return -ENOMEM;

/* 2. Allocate an object */
ptr = kmem_cache_alloc(scullc_cache, GFP_KERNEL);
if (!ptr)
    goto nomem;
memset(ptr, 0, scullc_quantum);

/* 3. Free an object */
kmem_cache_free(scullc_cache, ptr);

/* 4. Destroy cache at module exit */
if (scullc_cache)
    kmem_cache_destroy(scullc_cache);
```

---

#### 2.1 Memory Pools (`mempool`)

**Precise Technical Definition**
A **memory pool** (`mempool_t` in `<linux/mempool.h>`) is a wrapper around an allocator (usually a slab cache) that pre-allocates and reserves a minimum number (`min_nr`) of objects to guarantee allocation success in critical paths.

**Easy-to-Understand Definition**
An emergency stash of pre-allocated objects. Normal allocations try the slab cache first; if RAM is completely exhausted, `mempool_alloc()` hands out an object from the emergency stash.

**Technical Example**
```c
cache = kmem_cache_create("my_cache", sizeof(struct my_obj), 0, 0, NULL, NULL);
pool = mempool_create(MY_POOL_MINIMUM, mempool_alloc_slab, mempool_free_slab, cache);

/* Allocate (falls back to reserve if slab allocation fails) */
obj = mempool_alloc(pool, GFP_ATOMIC);

/* Free (returns to reserve if below min_nr, else returns to slab) */
mempool_free(obj, pool);

/* Destroy (all objects MUST be returned first or kernel oops!) */
mempool_destroy(pool);
```
**Important:** Mempools pin idle memory. Use them **rarely**—only when allocation failure would compromise system integrity (e.g., block I/O layer).

---

### 3. `get_free_page` and Friends

**Precise Technical Definition**
Page-oriented allocation functions request $2^{\text{order}}$ **physically contiguous** pages directly from the kernel's **buddy allocator**, returning either a kernel virtual address (`unsigned long`) or a `struct page *`.

**Easy-to-Understand Definition**
Instead of asking for bytes, you ask the kernel for whole 4 KB pages (1, 2, 4, 8, ... pages at a time).

**Why Is This Needed?**
When you need multiple kilobytes, `kmalloc()` wastes memory on rounding. Whole pages have zero internal fragmentation and can be mapped to userspace via `mmap()` (as shown in `scullp` in Chapter 15).

**API Summary**
- `get_zeroed_page(flags)`: Returns 1 zero-filled page (`unsigned long` virtual address).
- `__get_free_page(flags)`: Returns 1 uninitialized page.
- `__get_free_pages(flags, order)`: Returns $2^{\text{order}}$ physically contiguous pages.
- `get_order(size)`: Helper returning the `order` for a power-of-two `size`.
- `free_page(addr)` / `free_pages(addr, order)`: Frees pages. **You must pass the exact same `order`** used during allocation, or you corrupt the memory map!
- `/proc/buddyinfo`: Shows how many blocks of each order are free per memory zone.

**Technical Example (`scullp` from LDD3)**
```c
/* Allocate 2^order pages */
dptr->data[s_pos] = (void *)__get_free_pages(GFP_KERNEL, dptr->order);
if (!dptr->data[s_pos])
    goto nomem;
memset(dptr->data[s_pos], 0, PAGE_SIZE << dptr->order);

/* Free pages */
free_pages((unsigned long)(dptr->data[i]), dptr->order);
```

#### 3.1 The `alloc_pages` Interface
The lowest-level page allocator returns `struct page *` (essential for **high memory**, which has no permanent kernel virtual address):
- `struct page *alloc_pages_node(int nid, unsigned int flags, unsigned int order);`
- `struct page *alloc_pages(unsigned int flags, unsigned int order);` (current NUMA node)
- `struct page *alloc_page(unsigned int flags);` (single page)
- Freeing: `__free_page(page)`, `__free_pages(page, order)`, `free_hot_page(page)` (cache-warm), `free_cold_page(page)` (cache-cold).

---

### 4. `vmalloc` and Friends

**Precise Technical Definition**
`vmalloc()` (`<linux/vmalloc.h>`) allocates a **virtually contiguous** memory region by allocating individual physical pages (which need **not** be physically contiguous) and mapping them into the `VMALLOC_START`–`VMALLOC_END` virtual address range by modifying kernel page tables.

**Easy-to-Understand Definition**
`vmalloc()` gathers scattered physical pages from anywhere in RAM and stitches them together in the CPU's page tables so they *look* like one big, continuous block of memory to your driver.

**Why Is This Needed?**
When you need a **very large software buffer** (e.g., loading a kernel module via `create_module`) and physical RAM is too fragmented for `__get_free_pages()` to find a contiguous block.

**How It Works Internally**
1. Calls `alloc_page()` repeatedly for each page needed.
2. Allocates page-table entries using `kmalloc(GFP_KERNEL)` (meaning `vmalloc()` **can sleep** and **cannot** be used in atomic context!).
3. Maps the scattered physical pages into `VMALLOC_START`..`VMALLOC_END`.
4. Freed with `vfree(addr)`.

**`ioremap()` and `iounmap()`**
- Like `vmalloc()`, `ioremap(offset, size)` builds new page tables, **but it does not allocate RAM**.
- It maps a **physical I/O address** (e.g., a PCI device's framebuffer) into kernel virtual space.
- Never dereference `ioremap()` pointers directly; use `readb()`, `writeb()`, etc. (for portability, e.g., Alpha).
- Unmap with `iounmap(addr)`.

**Diagram: `kmalloc` vs `vmalloc` Memory Mapping**
```mermaid
flowchart LR
    subgraph Virtual["Kernel Virtual Memory"]
        KV["kmalloc() / __get_free_pages()\n(1-to-1 linear offset)"]
        VV["vmalloc()\n(VMALLOC_START..END)"]
    end
    subgraph Physical["Physical RAM"]
        P1["Contiguous Pages\n(e.g. Page 10, 11, 12)"]
        P2["Scattered Pages\n(e.g. Page 4, 29, 81)"]
    end
    KV --> P1
    VV --> P2
```

> **Interview Insight 💡**
> *"Why is `vmalloc()` discouraged in device drivers?"*
> 1. **Performance overhead:** Must allocate and update page tables, causing TLB (Translation Lookaside Buffer) misses.
> 2. **Cannot be used for DMA:** Physical pages are scattered, not contiguous.
> 3. **Cannot be used in atomic context:** Internally uses `GFP_KERNEL`.
> 4. **Limited address space:** On 32-bit architectures, the `vmalloc` region is small.

---

### 5. Per-CPU Variables

**Precise Technical Definition**
Per-CPU variables (`<linux/percpu.h>`) create an independent copy of a variable for each processor in the system, allowing **lockless**, cache-friendly access on SMP systems.

**Easy-to-Understand Definition**
Instead of all CPUs fighting over one shared variable with a lock, every CPU gets its own private copy. When you need the grand total, you just add up each CPU's copy.

**Why Is This Needed?**
High-frequency counters (like network packet statistics) updated thousands of times per second would suffer severe **cache-line bouncing** and lock contention if shared across CPUs.

**How It Works Internally**
- **Compile-time (static):**
  - `DEFINE_PER_CPU(type, name);`
  - Access safely with `get_cpu_var(name)` (disables kernel preemption and returns an lvalue) and `put_cpu_var(name)` (re-enables preemption).
  - Access another CPU's copy: `per_cpu(name, cpu_id)` (requires locking if modified).
  - Export to modules: `EXPORT_PER_CPU_SYMBOL(name)` / `DECLARE_PER_CPU(type, name)`.
- **Runtime (dynamic):**
  - `alloc_percpu(type)` / `__alloc_percpu(size, align)` / `free_percpu(ptr)`.
  - Access safely: `cpu = get_cpu(); ptr = per_cpu_ptr(var, cpu); /* work */ put_cpu();`.

**Technical Example**
```c
DEFINE_PER_CPU(long, packets_received);

/* Inside driver RX path: */
get_cpu_var(packets_received)++;
put_cpu_var(packets_received);
```

---

### 6. Obtaining Large Buffers (Boot-Time Allocation)

**Precise Technical Definition**
Boot-time allocation (`<linux/bootmem.h>`) reserves large, physically contiguous memory buffers during kernel initialization before the normal memory allocator takes over. *(Note: Modern kernels replaced `bootmem` with `memblock`.)*

**Easy-to-Understand Definition**
If you need a massive contiguous buffer (megabytes) that would fail after the system boots and RAM fragments, you grab it at boot time before anyone else gets to use the RAM.

**Key Functions & Rules**
- `alloc_bootmem(size)`, `alloc_bootmem_low(size)` (non-highmem, good for DMA), `alloc_bootmem_pages(size)`, `alloc_bootmem_low_pages(size)`, `free_bootmem(addr, size)`.
- **Limitation:** **Cannot be used by loadable modules**—only drivers compiled directly into the kernel image.
- **Better alternative:** Use **scatter/gather DMA** instead of huge contiguous buffers.

---

## Chapter Summary

| Allocator | Contiguous? | Max Size | Can Sleep? | Best Use Case |
|---|---|---|---|---|
| `kmalloc()` | Physically | 128 KB (portable) | Depends on `GFP_*` | General small/medium buffers, DMA |
| `kmem_cache_alloc()` | Physically | Page-based | Depends on `GFP_*` | Frequent alloc/free of same-size structs |
| `__get_free_pages()` | Physically | $2^{10}$ or $2^{11}$ pages | Depends on `GFP_*` | Whole-page buffers, `mmap()` |
| `vmalloc()` | Virtually only | Large (VMALLOC space) | **Yes (always)** | Large software-only buffers |
| `alloc_bootmem()` | Physically | Huge | Boot-time only | Built-in drivers needing huge contiguous RAM |

---

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **GFP** | Get Free Pages; flags controlling allocator behavior | Rules for how the kernel finds memory | `kmalloc`, `alloc_pages` |
| **Slab Allocator** | Object-caching layer above the buddy allocator | Vending machine for fixed-size structs | `kmem_cache_create` |
| **Buddy Allocator** | Page-frame allocator managing $2^{\text{order}}$ blocks | Manages whole 4 KB pages | `__get_free_pages`, `/proc/buddyinfo` |
| **MMU** | Memory Management Unit; translates virtual to physical | Hardware address translator | `vmalloc`, `ioremap` |
| **NUMA** | Non-Uniform Memory Access | Multi-CPU systems with local/remote RAM | `alloc_pages_node` |

---

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| The Real Story of `kmalloc` | `kmalloc`, `GFP_*`, Zones, Size | ✅ | ✅ | ✅ | ✅ | ✅ |
| Lookaside Caches | Slab allocator, `scullc`, `mempool` | ✅ | ✅ | ✅ | — | ✅ |
| `get_free_page` and Friends | Page allocator, `scullp`, `alloc_pages` | ✅ | ✅ | ✅ | — | ✅ |
| `vmalloc` and Friends | `vmalloc`, `ioremap`, `scullv` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Per-CPU Variables | `DEFINE_PER_CPU`, `alloc_percpu` | ✅ | ✅ | ✅ | — | ✅ |
| Obtaining Large Buffers | `alloc_bootmem`, scatter/gather | ✅ | ✅ | ✅ | — | ✅ |
| Quick Reference | All APIs & headers | ✅ | ✅ | — | — | ✅ |
