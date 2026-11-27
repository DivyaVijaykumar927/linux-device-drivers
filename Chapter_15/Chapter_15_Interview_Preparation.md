# Chapter 15 Interview Preparation — Memory Mapping and DMA

## Beginner Questions

### 1. What is the difference between a physical address, a kernel logical address, and a kernel virtual address?
- **Physical Address**: The actual address on the CPU's memory bus used to access RAM.
- **Kernel Logical Address**: A kernel-space address with a fixed, linear 1:1 offset to physical memory (`__pa()` / `__va()`). Returned by `kmalloc()`. Always physically contiguous.
- **Kernel Virtual Address**: A kernel-space address mapped through kernel page tables; may map non-contiguous physical pages. Returned by `vmalloc()` and `kmap()`.

### 2. Why does a device driver implement `mmap()`?
`mmap()` maps device memory or kernel buffers directly into a user-space process's virtual address space. This enables **zero-copy** I/O—user space can read/write the memory with normal pointers without `copy_to_user()` / `copy_from_user()` overhead.

### 3. What is a `struct page` and what is a PFN?
- `struct page` is the kernel's metadata structure representing a single **physical** page frame (tracking reference count, flags, mapping).
- **PFN (Page Frame Number)** is the integer index of a physical page: `PFN = phys_addr >> PAGE_SHIFT`.

### 4. What is DMA (Direct Memory Access), and why is it used?
DMA allows peripheral hardware to transfer data directly to/from system RAM without the CPU copying each byte. This frees the CPU for other work and achieves much higher throughput than Programmed I/O (PIO).

---

## Intermediate Questions

### 5. Compare `remap_pfn_range()` vs. `nopage()` (modern `fault()`). When do you use each?
- `remap_pfn_range()` maps a **contiguous** range of physical pages (typically device I/O memory or reserved RAM) into the VMA **upfront** during `mmap()`. It cannot map normal `kmalloc()` RAM (unless reserved) or `vmalloc()` memory.
- `nopage()` / `fault()` maps pages **on demand** (lazily) when user space first accesses an unmapped virtual address and triggers a page fault. It works for normal RAM (`get_page()`) and `vmalloc()` memory (`vmalloc_to_page()`).

### 6. Why must `pgprot_noncached()` be used when `mmap`-ing device registers?
Without `pgprot_noncached()`, the CPU caches reads and writes to the mapped region. Polling a hardware status register from user space would return stale cached values, and register writes could be delayed or reordered.

### 7. Compare Coherent DMA (`dma_alloc_coherent`) vs. Streaming DMA (`dma_map_single`).
- **Coherent DMA**: Long-lived, allocated once (e.g., for descriptor rings). Both CPU and device can access it simultaneously without manual cache synchronization (often uncached).
- **Streaming DMA**: Short-lived, mapped per-transfer for existing buffers (e.g., network packets). Strict ownership rules apply: once `dma_map_single()` is called, the CPU must not touch the buffer until `dma_unmap_single()` (or `dma_sync_single_for_cpu()`).

### 8. What is `get_user_pages()` used for?
It is used for **Direct I/O** (`O_DIRECT`): it faults in and **pins** (locks) user-space pages in physical RAM so they cannot be swapped out while a driver or DMA engine accesses them directly.

---

## Advanced Questions

### 9. Explain what happens to CPU caches during a Streaming DMA transfer (`DMA_TO_DEVICE` vs `DMA_FROM_DEVICE`).
- **`DMA_TO_DEVICE`** (RAM -> Device): `dma_map_single()` **flushes** (writes back) dirty CPU cache lines to RAM so the device reads the latest data.
- **`DMA_FROM_DEVICE`** (Device -> RAM): `dma_unmap_single()` (or `dma_sync_single_for_cpu()`) **invalidates** CPU cache lines covering the buffer so the CPU does not read stale cached data instead of the new data written by the device.

### 10. What is an IOMMU, and how does it help scatter/gather DMA?
An **IOMMU (I/O Memory Management Unit)** sits between peripheral buses and physical RAM, translating **bus addresses** to **physical addresses**. Even if a buffer is scattered across non-contiguous physical pages, the IOMMU can map them to a **contiguous** range of bus addresses, allowing a device without scatter/gather hardware support to perform a single contiguous DMA transfer.

---

## Scenario-Based Questions

### Scenario 1: You `mmap()` a 64 KB `vmalloc()` buffer to user space using `remap_pfn_range()`, and user space sees garbage or crashes. Why?
`vmalloc()` memory is only **virtually** contiguous, not **physically** contiguous. Passing its address to `remap_pfn_range()` maps consecutive physical pages starting from the first page, which belong to unrelated memory! **Fix**: Use `nopage()` / `fault()` and `vmalloc_to_page()` to map each page individually.

### Scenario 2: A network driver uses `dma_map_single(..., DMA_FROM_DEVICE)`, but occasionally sees old packet data in the buffer. What's wrong?
The CPU likely read the buffer **before** calling `dma_unmap_single()` or `dma_sync_single_for_cpu()`, causing it to read stale CPU cache lines, or it touched the buffer while the device owned it.

---

## Common Misconceptions to Avoid
1. *"Passing a `kmalloc()` pointer directly to hardware works on all systems."* -> **False.** Hardware needs a **bus address** (`dma_addr_t`) from `dma_map_single()` or `dma_alloc_coherent()`, not a kernel logical address.
2. *"Using `DMA_BIDIRECTIONAL` is always safe and has no downside."* -> **False.** It forces both cache flush and invalidation, hurting performance.
3. *"`vma->vm_ops->open()` is called when `mmap()` is invoked."* -> **False.** It is only called when a VMA is duplicated (e.g., `fork()`).

## Key Points Interviewers Test
- Address types (`__pa`, `__va`, `dma_addr_t`, IOMMU).
- `remap_pfn_range()` vs `nopage()`/`fault()`.
- Cache coherency in streaming vs coherent DMA.
- Pinning user pages with `get_user_pages()`.
