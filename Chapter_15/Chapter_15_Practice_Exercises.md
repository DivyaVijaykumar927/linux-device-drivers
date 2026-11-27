# Chapter 15 Practice Exercises — Memory Mapping and DMA

## Conceptual Questions
1. Why can't `__pa()` be used on an address returned by `vmalloc()`?
2. What is the difference between `PAGE_SIZE` and `PAGE_SHIFT`?
3. Why does `remap_pfn_range()` fail to map normal `kmalloc()` RAM unless pages are marked reserved?
4. In `dma_map_single()`, what does "CPU owns the buffer" vs. "device owns the buffer" mean?

## Code-Based Questions
5. **Fix the Bug**: A driver implements `mmap()` for a 4 KB `kmalloc()` buffer:
   ```c
   return remap_pfn_range(vma, vma->vm_start, __pa(kbuf) >> PAGE_SHIFT,
                          vma->vm_end - vma->vm_start, vma->vm_page_prot);
   ```
   What happens if user space `munmap()`s or `fork()`s, and how should normal RAM be mapped instead?

6. **Write a Streaming DMA Sequence**: Write the 4-step C code snippet to map a `void *buf` of `size` bytes for `DMA_FROM_DEVICE`, check for mapping errors, and unmap it.

## Debugging Exercises
7. **Stale Register Reads**: A user-space app `mmap()`s a PCI device's status register and loops `while (*status == 0);`. The hardware sets the bit, but the loop hangs forever. What flag was missing in `mmap()`?
8. **DMA Corruption on 64-bit System**: A 32-bit-only PCI device corrupts memory on a 16 GB RAM system. Which DMA setup call was likely omitted or misconfigured?

## Practical Linux Exercises
9. Run `cat /proc/self/maps` in your Linux terminal and identify the VMA regions (code, heap, stack, shared libraries).
10. Run `dmesg | grep -i iommu` or `dmesg | grep -i dma` to inspect how your Linux kernel initializes DMA and IOMMU on your machine.

---

## Solutions and Explanations
1. `vmalloc()` returns a **kernel virtual address** mapped via page tables to non-contiguous physical pages. `__pa()` only works for **kernel logical addresses** (linear 1:1 offset in low memory).
2. `PAGE_SIZE` is the size of a page in bytes (e.g., `4096`). `PAGE_SHIFT` is $\log_2(\text{PAGE\_SIZE})$ (e.g., `12`), used to convert addresses to PFNs (`addr >> PAGE_SHIFT`).
3. `remap_pfn_range()` is designed for device I/O memory or reserved pages; normal RAM pages are managed by the kernel's page allocator and reference-counting, which `remap_pfn_range()` bypasses.
4. When the **device owns the buffer** (between `dma_map_single` and `dma_unmap_single`), the CPU must not read or write it, because cache lines could become dirty or stale.
5. `remap_pfn_range()` will not properly manage reference counts for normal RAM. Instead, implement `vma->vm_ops->fault` (or `nopage` in 2.6) and return `virt_to_page(kbuf)` after calling `get_page(page)`.
6. ```c
   dma_addr_t dma_handle = dma_map_single(dev, buf, size, DMA_FROM_DEVICE);
   if (dma_mapping_error(dev, dma_handle))
       return -EIO;
   /* Trigger hardware DMA to dma_handle, wait for completion */
   dma_unmap_single(dev, dma_handle, size, DMA_FROM_DEVICE);
   ```
7. `vma->vm_page_prot = pgprot_noncached(vma->vm_page_prot);` was missing, so the CPU cached the register value.
8. `dma_set_mask(dev, DMA_BIT_MASK(32))` was omitted, so the kernel didn't know the device couldn't address >4 GB RAM (and didn't use bounce buffers).
