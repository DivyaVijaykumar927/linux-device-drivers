# Chapter 15 Quick Revision Sheet — Memory Mapping and DMA

## Key Definitions (One-Liners)
- **User Virtual Address**: Process-specific address translated by the MMU.
- **Physical Address**: Address on the CPU memory bus to RAM.
- **Bus Address (`dma_addr_t`)**: Address used by peripherals on the bus (may be translated by IOMMU).
- **Kernel Logical Address**: Kernel address with fixed linear offset to physical RAM (`kmalloc`).
- **Kernel Virtual Address**: Kernel address mapped via page tables (`vmalloc`, `kmap`).
- **PFN**: Page Frame Number (`phys_addr >> PAGE_SHIFT`).
- **VMA (`vm_area_struct`)**: Contiguous virtual address region in a process.
- **Coherent DMA**: Long-lived, cache-coherent shared DMA memory.
- **Streaming DMA**: Short-lived, per-transfer DMA mapping with strict ownership.

## Important APIs
- `remap_pfn_range(vma, virt_addr, pfn, size, prot)` -> Maps contiguous physical pages into a VMA (`0` or `-EAGAIN`).
- `pgprot_noncached(prot)` -> Disables CPU caching for mapped I/O registers.
- `get_user_pages(...)` / `pin_user_pages(...)` -> Pins user-space pages in RAM for Direct I/O.
- `dma_set_mask(dev, mask)` -> Sets device DMA addressing capability (e.g., `DMA_BIT_MASK(32)`).
- `dma_alloc_coherent(dev, size, &dma_handle, gfp)` -> Allocates coherent DMA buffer (`void *` CPU addr).
- `dma_map_single(dev, ptr, size, dir)` -> Maps buffer for streaming DMA (`dma_addr_t`).
- `dma_unmap_single(dev, dma_handle, size, dir)` -> Unmaps streaming DMA buffer.
- `dma_map_sg(dev, sg, nents, dir)` -> Maps scatter/gather list (`int` mapped entries).

## Important Data Structures
- `struct page`: Represents one physical page frame (`count`, `flags`, `virtual`).
- `struct vm_area_struct`: Represents a process VMA (`vm_start`, `vm_end`, `vm_pgoff`, `vm_page_prot`, `vm_ops`).
- `struct vm_operations_struct`: VMA callbacks (`open`, `close`, `nopage`/`fault`).
- `struct scatterlist`: Represents one segment in a scatter/gather DMA list.

## Important Workflows
**`mmap()` Flow**:
1. User calls `mmap()` -> Kernel creates `vm_area_struct` -> Calls `f_op->mmap(filp, vma)`.
2. Driver calls `remap_pfn_range()` (for I/O/reserved) OR sets `vma->vm_ops` with `fault()`/`nopage()` (for RAM/`vmalloc`).

**Streaming DMA Flow**:
1. `dma_map_single()` (flushes cache if `TO_DEVICE`) -> 2. Program device with `dma_addr_t` -> 3. Wait for IRQ -> 4. `dma_unmap_single()` (invalidates cache if `FROM_DEVICE`).

## Chapter at a Glance
```mermaid
flowchart TD
    CH15["Chapter 15: Memory Mapping & DMA"] --> MM["Linux Memory Management<br/>(5 Address Types, struct page, VMA)"]
    CH15 --> MMAP["mmap Device Operation<br/>(remap_pfn_range, fault/nopage)"]
    CH15 --> DIO["Direct I/O<br/>(get_user_pages, O_DIRECT)"]
    CH15 --> DMA["Direct Memory Access<br/>(Coherent vs Streaming, scatterlist)"]
```
