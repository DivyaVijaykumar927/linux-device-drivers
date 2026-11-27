# Chapter 8 Practice Exercises — Allocating Memory

## Conceptual Questions
1. Explain why `kmalloc()` has a portable upper limit of 128 KB, and what happens if you request 65 bytes.
2. What is the difference between `GFP_NOFS` and `GFP_NOIO`? Give a subsystem example where each is required.
3. Why is `mempool_create()` discouraged in normal device drivers?

## Code-Based Questions
4. **Spot the Bug:**
   ```c
   irqreturn_t my_irq_handler(int irq, void *dev_id) {
       char *buf = kmalloc(1024, GFP_KERNEL);
       if (!buf) return IRQ_NONE;
       /* ... */
       kfree(buf);
       return IRQ_HANDLED;
   }
   ```
5. **Spot the Bug:**
   ```c
   unsigned long addr = __get_free_pages(GFP_KERNEL, 3);
   /* ... */
   free_pages(addr, 2);
   ```

## Debugging Exercises
6. Your module's `rmmod` prints a warning or fails during `kmem_cache_destroy(my_cache)`. What is the most likely cause, and how do you verify it using `/proc/slabinfo`?

## Practical Linux Exercises
7. Run `cat /proc/buddyinfo` on your Linux machine and inspect the available page blocks for `DMA`, `DMA32`/`Normal` zones across orders 0–10.
8. Run `sudo cat /proc/slabinfo | head -n 20` to observe active kernel slab caches, active objects, and object sizes.

## Scenario-Based Questions
9. You are writing a driver that allocates 10,000 `struct packet_desc` (each 96 bytes) per second. Should you use `kmalloc()`, `vmalloc()`, or `kmem_cache_create()`? Why?

---

## Solutions and Explanations
1. `kmalloc()` allocates from fixed-size physically contiguous slab pools backed by the buddy allocator. Requesting 65 bytes rounds up to 128 bytes (internal fragmentation).
2. `GFP_NOFS` forbids filesystem calls; `GFP_NOIO` forbids all I/O. Used in filesystems and block/VM layers to prevent recursive deadlocks during memory reclaim.
3. Mempools pin idle memory that cannot be used by the rest of the system. Drivers should handle allocation failures gracefully instead.
4. **Bug:** `GFP_KERNEL` is used inside an interrupt handler (`my_irq_handler`), which is atomic context and cannot sleep. **Fix:** Use `GFP_ATOMIC`.
5. **Bug:** Allocated with `order = 3` (8 pages) but freed with `order = 2` (4 pages), corrupting the buddy allocator. **Fix:** Pass `order = 3` to `free_pages(addr, 3)`.
6. **Cause:** Not all objects allocated from `my_cache` were freed with `kmem_cache_free()` before `kmem_cache_destroy()`. Check `/proc/slabinfo` for `<active_objs> > 0`.
7. *Practical output varies by machine; higher orders (e.g., order 9–10) typically have fewer free blocks due to fragmentation.*
8. *Practical output shows slab names, `<active_objs>`, `<num_objs>`, `<objsize>`.*
9. Use `kmem_cache_create()` (slab cache) because it avoids 96→128 byte rounding waste, packs objects densely, and improves cache locality.
