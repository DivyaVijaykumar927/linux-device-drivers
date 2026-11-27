# Chapter 8 Interview Preparation — Allocating Memory

## Beginner Questions

1. **What is the difference between `kmalloc()` and `malloc()`?**
   - `malloc()` is a userspace glibc function that allocates virtual memory lazily (backed by physical pages only on page fault), can be swapped out, and is not physically contiguous. `kmalloc()` is a kernel-space API that allocates physically contiguous, non-swappable RAM immediately, and has a portable upper limit of 128 KB.

2. **Does `kmalloc()` zero out the memory it allocates?**
   - **No.** `kmalloc()` leaves previous contents intact. You must call `memset()` (or use `kzalloc()` in modern kernels) before exposing the buffer to userspace or a device to avoid leaking sensitive kernel data.

3. **When do you use `GFP_KERNEL` vs `GFP_ATOMIC`?**
   - Use `GFP_KERNEL` in **process context** (e.g., `read`/`write` syscalls) where the caller is allowed to sleep while the kernel reclaims memory.
   - Use `GFP_ATOMIC` in **atomic context** (interrupt handlers, tasklets, timers, or while holding a spinlock) where sleeping is strictly forbidden.

4. **What are the three main Linux memory zones?**
   - `ZONE_DMA` (first 16 MB on x86 for legacy ISA DMA), `ZONE_NORMAL` (regularly mapped kernel RAM), and `ZONE_HIGHMEM` (RAM above ~896 MB on 32-bit systems that is not permanently mapped into kernel virtual space).

---

## Intermediate Questions

1. **What happens if you call `kmalloc(size, GFP_KERNEL)` inside an interrupt handler or while holding a spinlock?**
   - If memory is low, `kmalloc` may attempt to sleep (`schedule()`). Sleeping in atomic context is illegal and triggers a kernel BUG/panic ("scheduling while atomic").

2. **Compare `kmalloc()` and `vmalloc()`. When should you use each?**
   - `kmalloc()` returns **physically contiguous** memory (via slab caches), is fast, has no page-table setup overhead, and works in atomic context with `GFP_ATOMIC`.
   - `vmalloc()` returns **virtually contiguous** memory backed by scattered physical pages, has page-table & TLB overhead, **cannot** be used for DMA, and **cannot** be used in atomic context (it uses `GFP_KERNEL` internally). Use `vmalloc()` only for large software-only buffers.

3. **Why would a driver use a lookaside cache (`kmem_cache_create`) instead of `kmalloc()`?**
   - When allocating and freeing many objects of the exact same size repeatedly, a slab cache eliminates power-of-two rounding waste, reduces fragmentation, improves CPU cache locality (`SLAB_HWCACHE_ALIGN`), and provides usage stats in `/proc/slabinfo`.

4. **What is the difference between `vmalloc()` and `ioremap()`?**
   - Both modify kernel page tables to map physical addresses into virtual space. However, `vmalloc()` **allocates new RAM pages** and maps them, whereas `ioremap()` **does not allocate RAM**—it maps an existing physical I/O address range (like a PCI device's registers or framebuffer) into kernel virtual space.

---

## Advanced Questions

1. **Why do we need `get_cpu_var()` / `put_cpu_var()` for per-CPU variables if each CPU has its own copy?**
   - Because Linux 2.6+ kernels are **preemptible**. Without disabling preemption, a thread could read/modify its per-CPU variable, get preempted or migrated to another CPU mid-operation, and corrupt the state. `get_cpu_var()` disables preemption; `put_cpu_var()` re-enables it.

2. **Why does `alloc_pages()` return `struct page *` instead of a virtual address?**
   - Because `alloc_pages()` can allocate from `ZONE_HIGHMEM` on 32-bit systems, and high memory pages do not have a permanent kernel virtual address. `struct page` uniquely identifies any physical page frame regardless of whether it is mapped.

3. **What happens if you call `free_pages(addr, order)` with a different `order` than you passed to `__get_free_pages(flags, order)`?**
   - The buddy allocator's memory map becomes corrupted, leading to use-after-free bugs, memory leaks, or a kernel panic later.

---

## Scenario-Based Questions

1. **Scenario:** Your network driver's interrupt handler needs to allocate a 2 KB packet buffer. Which allocator and flag should you use?
   - **Answer:** `kmalloc(2048, GFP_ATOMIC)` (or `netdev_alloc_skb` / `alloc_skb(..., GFP_ATOMIC)` in networking). Never `GFP_KERNEL` and never `vmalloc()` because you are in atomic (interrupt) context.

2. **Scenario:** Your built-in driver needs a 16 MB physically contiguous buffer for a legacy DMA engine that doesn't support scatter/gather. `kmalloc()` and `__get_free_pages()` fail. What are your options?
   - **Answer:** Use boot-time allocation (`alloc_bootmem_low_pages()` in LDD3 / `memblock_alloc()` in modern kernels) since the driver is built into the kernel. Better yet, redesign the hardware/driver to use scatter/gather DMA if possible.

---

## Common Misconceptions to Avoid
- Thinking `kmalloc()` returns a physical address (it returns a kernel virtual address).
- Thinking `vmalloc()` can be used with `GFP_ATOMIC` (it cannot; it has no `gfp` parameter and always uses `GFP_KERNEL` internally).
- Thinking `kmem_cache_destroy()` automatically frees leaked objects (it fails if any objects are still allocated).

## Key Points Interviewers Test
- Process context vs. atomic context (`GFP_KERNEL` vs. `GFP_ATOMIC`).
- Physical contiguity (`kmalloc`, `__get_free_pages`) vs. virtual contiguity (`vmalloc`).
- Slab allocator vs. buddy allocator.
- Preemption safety with per-CPU variables.
