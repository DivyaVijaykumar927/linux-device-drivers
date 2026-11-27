# Chapter 8 Quick Revision Sheet — Allocating Memory

## Key Definitions (One-Liners)
- **`kmalloc()`:** Allocates physically contiguous, uninitialized kernel memory from fixed-size slab pools.
- **Slab Allocator:** Object-caching layer (`kmem_cache_t`) for fast, dense allocation of same-size structs.
- **Buddy Allocator:** Page-frame allocator managing $2^{\text{order}}$ physically contiguous pages.
- **`vmalloc()`:** Allocates virtually contiguous memory from scattered physical pages by updating page tables.
- **`ioremap()`:** Maps physical I/O addresses into kernel virtual space without allocating RAM.
- **Per-CPU Variable:** Variable with an independent copy per CPU for lockless SMP access.

## Important APIs
- `void *kmalloc(size_t size, int flags);` / `void kfree(const void *obj);` (`<linux/slab.h>`)
- `kmem_cache_t *kmem_cache_create(name, size, offset, flags, ctor, dtor);` / `kmem_cache_alloc()` / `kmem_cache_free()` / `kmem_cache_destroy()`
- `mempool_t *mempool_create(min_nr, alloc_fn, free_fn, data);` / `mempool_alloc()` / `mempool_free()` / `mempool_destroy()` (`<linux/mempool.h>`)
- `unsigned long get_zeroed_page(flags);` / `__get_free_page(flags);` / `__get_free_pages(flags, order);` / `free_pages(addr, order);`
- `struct page *alloc_pages(flags, order);` / `__free_pages(page, order);`
- `void *vmalloc(unsigned long size);` / `void vfree(void *addr);` (`<linux/vmalloc.h>`)
- `void *ioremap(unsigned long offset, unsigned long size);` / `void iounmap(void *addr);` (`<asm/io.h>`)
- `DEFINE_PER_CPU(type, name);` / `get_cpu_var(var);` / `put_cpu_var(var);` / `alloc_percpu(type);` / `free_percpu(var);` (`<linux/percpu.h>`)
- `void *alloc_bootmem_low_pages(unsigned long size);` / `free_bootmem(addr, size);` (`<linux/bootmem.h>`)

## Important Commands/Files
- `/proc/slabinfo`: Statistics on kernel slab caches.
- `/proc/buddyinfo`: Free page blocks per order and memory zone.
- `/proc/kallsyms`: Shows module symbols in `vmalloc` space vs kernel proper.

## Critical Concepts
- **Never sleep in atomic context:** Always use `GFP_ATOMIC` in IRQs, tasklets, timers, and spinlocks.
- **`kmalloc` max:** 128 KB portable; larger needs `__get_free_pages()` or `vmalloc()`.
- **`vmalloc` cannot be used for DMA** (not physically contiguous) and **cannot be used in atomic context** (uses `GFP_KERNEL`).

## Chapter at a Glance
```mermaid
flowchart TD
    A["Kernel Memory Request"] --> B{"Need physically contiguous?"}
    B -- Yes --> C{"Size?"}
    C -- "<= 128 KB" --> D["kmalloc() / kmem_cache_alloc()"]
    C -- "Whole pages" --> E["__get_free_pages() / alloc_pages()"]
    C -- "Huge (boot-time)" --> F["alloc_bootmem_low_pages()"]
    B -- No --> G["vmalloc() (software buffer only)"]
```
