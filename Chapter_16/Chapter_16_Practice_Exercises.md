# Chapter 16 Practice Exercises — Block Drivers

## Conceptual Questions
1. Explain why `struct block_device_operations` does not contain `read()` or `write()` function pointers.
2. What happens if `blk_queue_bounce_limit()` is left at its default (`BLK_BOUNCE_HIGH`) on a 32-bit system with high memory?
3. Why does `elv_next_request()` mark a request as active without removing it from the queue?

## Code-Based Questions
4. Write the initialization sequence for a `struct gendisk` for a device with 16 minors, 512-byte sectors, and capacity `1024 * 1024` bytes.
5. Given a `struct bio *bio`, write a loop using `bio_for_each_segment` that maps each segment with `__bio_kmap_atomic()` and unmaps it with `__bio_kunmap_atomic()`.

## Debugging Exercises
6. **Find the Bug:**
   ```c
   dev->gd = alloc_disk(16);
   dev->gd->major = my_major;
   dev->gd->fops = &my_ops;
   add_disk(dev->gd);
   dev->queue = blk_init_queue(my_request, &dev->lock);
   dev->gd->queue = dev->queue;
   ```
   What will happen when this module loads, and how do you fix it?

7. **Find the Bug:**
   ```c
   static void my_request(request_queue_t *q) {
       struct request *req;
       while ((req = elv_next_request(q)) != NULL) {
           /* transfer data */
           bio_endio(req->bio, req->bio->bi_size, 0);
       }
   }
   ```
   Identify two bugs in this `request()` function.

## Practical Linux Exercises
8. Inspect `/proc/devices` and `/proc/partitions` on your Linux machine. Identify the major numbers of your block devices (e.g., `nvme`, `sd`, `loop`).
9. Check which I/O scheduler is active for your primary disk using `/sys/block/<disk>/queue/scheduler`.

---

## Solutions and Explanations
1. Block I/O is asynchronous, buffered by the page cache, and scheduled/merged by the I/O scheduler. Requests are submitted via `request_queue_t` rather than synchronous `read()`/`write()` calls.
2. The block layer allocates **bounce buffers** in low memory for any I/O targeting high-memory pages, copying data to/from the bounce buffer, which hurts performance.
3. Marking it active prevents the I/O scheduler from merging new `bio`s into it while the driver is processing it, while keeping it at the head of the queue until completed.
4.
   ```c
   dev->gd = alloc_disk(16);
   if (!dev->gd) return -ENOMEM;
   dev->gd->major = my_major;
   dev->gd->first_minor = 0;
   dev->gd->fops = &my_ops;
   dev->gd->queue = dev->queue;
   dev->gd->private_data = dev;
   snprintf(dev->gd->disk_name, 32, "mydisk0");
   set_capacity(dev->gd, (1024 * 1024) / 512);
   add_disk(dev->gd);
   ```
5.
   ```c
   int i;
   struct bio_vec *bvec;
   bio_for_each_segment(bvec, bio, i) {
       char *buffer = __bio_kmap_atomic(bio, i, KM_USER0);
       /* use buffer for bvec->bv_len bytes */
       __bio_kunmap_atomic(buffer, KM_USER0);
   }
   ```
6. **Bug:** `add_disk()` is called *before* `blk_init_queue()`. The kernel immediately tries to read the partition table through `dev->gd->queue` (which is `NULL`), causing a kernel oops/panic. **Fix:** Initialize `dev->queue` and assign `dev->gd->queue` *before* calling `add_disk()`.
7. **Bugs:** (1) `bio_endio()` must never be called from a `request()` function—use `end_that_request_first()` + `blkdev_dequeue_request()` + `end_that_request_last()` (or `end_request()`). (2) Because the request is never dequeued, `elv_next_request(q)` will return the exact same request in an infinite loop.
