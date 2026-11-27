# Chapter 16 Interview Preparation — Block Drivers

## Beginner Questions

1. **What is the difference between a character driver and a block driver?**
   - **Answer:** A character driver transfers a stream of bytes sequentially (e.g., serial port, keyboard) and implements `read()`/`write()` directly in `struct file_operations`. A block driver transfers fixed-size blocks at random positions (e.g., disks, SSDs), integrates with the virtual memory/page cache, and has no `read()`/`write()` in `struct block_device_operations`—I/O is handled asynchronously via a `request_queue`.

2. **What is the difference between a sector and a block in Linux?**
   - **Answer:** A **sector** is the smallest hardware-addressable unit; the Linux kernel block layer universally expresses sector offsets and counts in **512-byte** units (`sector_t`). A **block** is a filesystem/VFS (Virtual File System) logical unit (typically 4096 bytes, matching `PAGE_SIZE`), made up of multiple contiguous sectors.

3. **Why is `register_blkdev()` optional in Linux 2.6+?**
   - **Answer:** `register_blkdev()` only allocates a dynamic major number (if `major == 0`) and creates an entry in `/proc/devices`. It does not make any disk available to the system—that is done by `alloc_disk()` and `add_disk()`.

---

## Intermediate Questions

4. **Why must `add_disk()` be the very last step in block driver initialization?**
   - **Answer:** As soon as `add_disk(gd)` is called, the disk is live. The kernel immediately submits I/O requests (such as reading sector 0 to probe the partition table) *before `add_disk()` even returns*. If the request queue, spinlock, or backing memory is not yet initialized, the kernel will crash.

5. **What is the relationship between `struct request_queue`, `struct request`, `struct bio`, and `struct bio_vec`?**
   - **Answer:** A `request_queue` holds queued `struct request`s sorted/merged by an I/O scheduler. Each `struct request` represents a contiguous range of sectors on disk and contains a linked list of `struct bio`s. Each `struct bio` contains an array of `struct bio_vec`s (`bv_page`, `bv_len`, `bv_offset`), each pointing to a physical `struct page` in memory.

6. **In what context does the `request()` function execute, and what rules must it follow?**
   - **Answer:** It executes in **atomic context** with the queue's spinlock held, and usually asynchronously outside the initiating userspace process's context. Therefore, it **cannot sleep**, must not access userspace pointers directly, and must reacquire the queue lock before returning if it temporarily drops it.

---

## Advanced Questions

7. **When and why would you use `make_request_fn` instead of a standard `request()` function?**
   - **Answer:** Standard `request_queue`s use an I/O scheduler (elevator) to sort and merge requests, which is designed to minimize mechanical disk head seeks. For truly random-access devices (RAM disks, flash arrays) or stacking drivers (software RAID, LVM), sorting/stalling is pure overhead. Using `blk_alloc_queue()` + `blk_queue_make_request()` bypasses request queuing and delivers `struct bio` directly to the driver, which completes it with `bio_endio()`.

8. **What are barrier requests (`blk_barrier_rq`) and why are they critical?**
   - **Answer:** I/O schedulers and disk controllers reorder writes for performance. However, journaling filesystems and databases require strict ordering (e.g., journal log must be persistent on physical media before data blocks are written). A barrier request (`REQ_HARDBARRIER`) forces the driver/hardware to flush the write to persistent media before starting any subsequent requests.

9. **How does LDD3's single-queue model differ from modern Linux `blk-mq`?**
   - **Answer:** LDD3 uses a single `request_queue` protected by a single `spinlock_t`. On multi-core systems with high-speed NVMe SSDs, that single lock causes severe contention. Modern Linux uses **`blk-mq` (Multi-Queue Block Layer)**, which provides per-CPU software staging queues and per-hardware-queue dispatch queues, eliminating global lock contention.

---

## Scenario-Based Questions

10. **Scenario:** Your block device has 2048-byte hardware sectors, but your driver is seeing corrupt offsets. Why?
    - **Answer:** You forgot to scale sector numbers. Even if you call `blk_queue_hardsect_size(q, 2048)` (which ensures requests are 2048-byte aligned and sized), the kernel **always** passes sector numbers (`req->sector`, `bio->bi_sector`, `set_capacity()`) in **512-byte** units. You must divide by `2048 / 512 = 4` when talking to hardware.

11. **Scenario:** Your `sbull_open()` function calls `spin_lock(&dev->lock)` and then `del_timer_sync(&dev->timer)`, and the kernel deadlocks. Why?
    - **Answer:** `del_timer_sync()` waits for any currently running timer handler to finish. If the timer handler is running on another CPU and tries to acquire `dev->lock`, `del_timer_sync()` will spin forever waiting for the timer, while the timer spins forever waiting for `dev->lock`. Always call `del_timer_sync()` *before* acquiring the spinlock.

---

## Common Misconceptions to Avoid
- ❌ Calling `bio_endio()` inside a normal `request()` function (use `end_that_request_first()` / `end_that_request_last()` instead; `bio_endio()` is only for `make_request_fn`).
- ❌ Calling `add_disk_randomness()` in a RAM disk driver (memory-based timing is not random).
- ❌ Assuming `elv_next_request()` removes the request from the queue (it leaves it on the queue and marks it active; use `blkdev_dequeue_request()` to remove it).

---

## Key Points Interviewers Test
- Atomic context & spinlock rules in `request()`.
- 512-byte kernel sector convention vs. hardware sector size.
- `gendisk` lifecycle (`alloc_disk` -> `add_disk` -> `del_gendisk`).
- `bio` / `bio_vec` scatter-gather structure and `kmap_atomic` for high memory.
- Single-queue (`blk_init_queue`) vs. `make_request_fn` vs. modern `blk-mq`.
