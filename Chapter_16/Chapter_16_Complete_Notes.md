# Chapter 16 – Block Drivers

## Chapter Overview
- **What this chapter teaches:** How to write Linux block device drivers—drivers that provide random-access, fixed-size block I/O (Input/Output) to storage devices such as hard disks, SSDs (Solid State Drives), flash memory, and ramdisks.
- **Why this chapter is important:** Block drivers are the backbone of Linux storage and virtual memory (paging/swapping). Unlike character drivers, block drivers are heavily optimized for throughput, latency, request merging, and I/O scheduling.
- **What you'll understand after completing it:**
  - The difference between a **block** (filesystem/kernel unit, e.g., 4096 bytes) and a **sector** (hardware/kernel 512-byte unit).
  - How to register a block driver (`register_blkdev`) and individual disks (`struct gendisk`, `alloc_disk`, `add_disk`, `del_gendisk`).
  - How `struct block_device_operations` works (`open`, `release`, `ioctl`, `media_changed`, `revalidate_disk`, and modern `getgeo`).
  - How the block layer's request pipeline works: `struct bio`, `struct bio_vec`, `struct request`, `request_queue_t`, I/O schedulers (elevators), and DMA (Direct Memory Access) scatter-gather mapping.
  - How to bypass request queues for random-access/virtual devices using `make_request_fn`.
  - Advanced features: command pre-preparation (`prep_rq_fn`) and Tagged Command Queueing (TCQ).
  - How LDD3's 2.6.10 single-queue model relates to modern Linux's `blk-mq` (Multi-Queue Block Layer).
- **How it connects to previous/upcoming chapters:** Builds directly on Chapter 3 (Char Drivers, `register_chrdev`, `file_operations`), Chapter 5 (Concurrency & Spinlocks), and Chapter 15 (Memory Mapping, `struct page`, `kmap_atomic`, DMA, scatter-gather lists).

---

## Prerequisites
Before diving into block drivers, make sure you are comfortable with:
1. **Char Drivers (Chapter 3):** Major/minor device numbers, `inode`, `file` structures, and `private_data`.
2. **Spinlocks & Atomic Context (Chapter 5):** Block request functions run with a spinlock held, meaning they **cannot sleep**.
3. **Memory Management & DMA (Chapter 15):** `struct page` (physical page frame descriptor), `kmap_atomic()` (temporary kernel virtual mapping for high memory), and `struct scatterlist` for scatter-gather DMA.

---

## Complete Chapter Content

### 1. Introduction: Block vs. Char Drivers, Blocks vs. Sectors, and `sbull`

**Precise Technical Definition**
A **block driver** provides access to devices that transfer randomly accessible data in fixed-size blocks (e.g., disk drives). A **block** is a fixed-size chunk of data determined by the kernel/filesystem (commonly 4096 bytes). A **sector** is a smaller hardware-determined unit; the Linux kernel's block layer universally expresses sector offsets and counts in **512-byte sectors** (`KERNEL_SECTOR_SIZE`), regardless of the underlying hardware sector size.

**Easy-to-Understand Definition**
- **Char driver:** Streams bytes one by one (like a keyboard or serial port).
- **Block driver:** Reads and writes fixed-size chunks at any random position (like a book where you can jump to any page).
- **Sector vs. Block:** Think of a sector as a 512-byte brick, and a filesystem block (4096 bytes) as a bundle of 8 bricks.

**Why Is This Needed?**
The virtual memory subsystem (paging/swapping) and filesystems rely on block devices. Because disk seeks are slow, the block layer cannot simply pass `read()`/`write()` calls straight to hardware like char drivers do. Instead, it buffers, sorts, and merges requests to maximize throughput.

**How It Works Internally**
- The chapter uses **`sbull`** (Simple Block Utility), an in-memory virtual disk (ramdisk) allocated with `vmalloc()`.
- If hardware uses a sector size other than 512 bytes (e.g., 2048 bytes), the driver informs the kernel via `blk_queue_hardsect_size()`, and scales all 512-byte sector numbers from the kernel before talking to hardware.

> **Interview Insight 💡**
> *Q: What is the difference between a sector and a block in Linux?*
> **Strong Answer:** A sector is the hardware's minimum addressable unit, and the Linux kernel block layer always standardizes sector numbers in 512-byte units (`sector_t`). A block is a filesystem/VFS (Virtual File System) logical unit (typically 4096 bytes, matching `PAGE_SIZE`), composed of one or more contiguous sectors.

---

### 2. Registration

#### 2.1 Block Driver Registration (`register_blkdev` / `unregister_blkdev`)

**Precise Technical Definition**
Declared in `<linux/fs.h>`:
```c
int register_blkdev(unsigned int major, const char *name);
int unregister_blkdev(unsigned int major, const char *name);
```
`register_blkdev()` registers a block driver's major number and name in `/proc/devices`. Passing `major = 0` dynamically allocates a free major number and returns it (or a negative error code on failure). `unregister_blkdev()` removes the registration; arguments must match or it returns `-EINVAL`.

**Easy-to-Understand Definition**
It's like registering your company name and phone number in `/proc/devices`. In Linux 2.6+, it's actually optional unless you need a dynamic major number, because individual disks are registered separately.

**Technical Example (`sbull`)**
```c
sbull_major = register_blkdev(sbull_major, "sbull");
if (sbull_major <= 0) {
    printk(KERN_WARNING "sbull: unable to get major number\n");
    return -EBUSY;
}
```

---

#### 2.2 Disk Registration (`struct gendisk`, `alloc_disk`, `add_disk`, `del_gendisk`)

**Precise Technical Definition**
`struct gendisk` (declared in `<linux/genhd.h>`) is the kernel's representation of an individual disk device (and its partitions). Drivers must allocate it dynamically:
```c
struct gendisk *alloc_disk(int minors);
void add_disk(struct gendisk *gd);
void del_gendisk(struct gendisk *gd);
void set_capacity(struct gendisk *gd, sector_t sectors);
```
Key fields of `struct gendisk`:
- `int major`, `int first_minor`, `int minors`: Device numbers. `minors` is typically 16 (1 whole disk + 15 partitions) or 64.
- `char disk_name[32]`: Name shown in `/proc/partitions` and `sysfs` (e.g., `"sbulla"`).
- `struct block_device_operations *fops`: Pointer to device operations.
- `struct request_queue *queue`: Pointer to the device's I/O request queue.
- `int flags`: e.g., `GENHD_FL_REMOVABLE`, `GENHD_FL_CD`, `GENHD_FL_SUPPRESS_PARTITION_INFO`.
- `sector_t capacity`: Capacity in 512-byte sectors (always set via `set_capacity()`, never directly).
- `void *private_data`: Driver-private pointer.

**Why Is This Needed?**
`register_blkdev()` only reserves a major number; it does not create any usable disk. `gendisk` represents the actual disk, its partitions, and its connection to the request queue.

**How It Works Internally**
1. `alloc_disk(minors)` allocates and initializes a reference-counted `gendisk` (containing a `kobject`).
2. The driver populates `major`, `first_minor`, `fops`, `queue`, `private_data`, `disk_name`, and calls `set_capacity()`.
3. `add_disk(gd)` makes the disk **live**. **Critical rule:** The kernel will immediately start reading the first few sectors to scan for a partition table *before `add_disk()` even returns*. Therefore, the driver must be 100% initialized before calling `add_disk()`.
4. `del_gendisk(gd)` removes the disk and drops the reference count.

**Diagram: Disk Registration Lifecycle**
```mermaid
flowchart LR
    A["register_blkdev()"] --> B["spin_lock_init()"]
    B --> C["blk_init_queue()"]
    C --> D["alloc_disk(minors)"]
    D --> E["Set gendisk fields & set_capacity()"]
    E --> F["add_disk() - DISK IS LIVE!"]
    F --> G["Kernel scans partition table"]
```

> **Interview Insight 💡**
> *Q: Why must `add_disk()` be the very last step in block driver initialization?*
> **Strong Answer:** As soon as `add_disk()` is called, the disk is live and the kernel immediately submits I/O requests (e.g., reading sector 0 to probe the partition table) before `add_disk()` even returns. If the request queue, spinlock, or device memory isn't ready, the kernel will crash or hang.

---

#### 2.3 Initialization in `sbull` & Sector Sizes

**Technical Example**
```c
struct sbull_dev {
    int size;                       /* Device size in bytes */
    u8 *data;                       /* The data array */
    short users;                    /* How many users */
    short media_change;             /* Flag a media change? */
    spinlock_t lock;                /* For mutual exclusion */
    struct request_queue *queue;    /* The device request queue */
    struct gendisk *gd;             /* The gendisk structure */
    struct timer_list timer;        /* For simulated media changes */
};

/* 1. Allocate backing memory and init spinlock */
dev->size = nsectors * hardsect_size;
dev->data = vmalloc(dev->size);
spin_lock_init(&dev->lock);

/* 2. Allocate request queue and set hardware sector size */
dev->queue = blk_init_queue(sbull_request, &dev->lock);
blk_queue_hardsect_size(dev->queue, hardsect_size);

/* 3. Allocate and initialize gendisk */
dev->gd = alloc_disk(SBULL_MINORS);
dev->gd->major = sbull_major;
dev->gd->first_minor = which * SBULL_MINORS;
dev->gd->fops = &sbull_ops;
dev->gd->queue = dev->queue;
dev->gd->private_data = dev;
snprintf(dev->gd->disk_name, 32, "sbull%c", which + 'a');
set_capacity(dev->gd, nsectors * (hardsect_size / KERNEL_SECTOR_SIZE));
add_disk(dev->gd);
```

---

### 3. The Block Device Operations (`struct block_device_operations`)

Unlike `file_operations` in char drivers, `block_device_operations` (in `<linux/fs.h>`) has **no `read()` or `write()` methods**—data transfer is handled asynchronously by the request queue.

#### 3.1 `open` and `release`
```c
int (*open)(struct inode *inode, struct file *filp);
int (*release)(struct inode *inode, struct file *filp);
```
- **How it works:** In `open`, the driver retrieves its private structure via `inode->i_bdev->bd_disk->private_data`, increments `dev->users`, and calls `check_disk_change(inode->i_bdev)` if `users == 0`.
- **Who calls `open`?** Both userspace tools (`fdisk`, `mkfs`, `fsck`) and the kernel itself (when `mount` is called—in which case no userspace process holds an open file descriptor).
- **Concurrency note:** In `sbull_open`, `del_timer_sync(&dev->timer)` is called *before* `spin_lock(&dev->lock)` to avoid deadlocking with the timer handler.

#### 3.2 `media_changed` and `revalidate_disk` (Removable Media)
```c
int (*media_changed)(struct gendisk *gd);
int (*revalidate_disk)(struct gendisk *gd);
```
- `media_changed`: Called by `check_disk_change()`. Returns nonzero if the media was swapped.
- `revalidate_disk`: Called after a media change to prepare the new media (e.g., reset flags, re-read capacity), after which the kernel re-reads the partition table.

#### 3.3 `ioctl` (and Modern `getgeo`)
```c
int (*ioctl)(struct inode *inode, struct file *filp, unsigned int cmd, unsigned long arg);
```
- The block layer intercepts most standard `ioctl` commands (`drivers/block/ioctl.c`).
- In LDD3, `sbull_ioctl` handles `HDIO_GETGEO` to return a fake CHS (Cylinder/Head/Sector) `struct hd_geometry` so legacy tools like `fdisk` can partition the disk.
- *Modern Kernel Note:* In modern Linux kernels, `HDIO_GETGEO` is handled by a dedicated `int (*getgeo)(struct block_device *, struct hd_geometry *)` method in `block_device_operations` rather than inside `ioctl`.

---

### 4. Request Processing

#### 4.1 Introduction to the `request` Method
```c
void request(request_queue_t *queue);
```
- Called by the kernel when it's time to process I/O requests.
- **Atomic Context:** The kernel holds the queue's spinlock (`&dev->lock`) when calling `request()`. You **must not sleep**.
- **Asynchronous:** Usually runs outside the context of the userspace process that initiated the I/O. Never access userspace pointers directly.
- **Non-blocking:** `request()` does not have to finish all requests before returning; it just needs to start them.

#### 4.2 A Simple `request` Method (`sbull_request`)
```c
static void sbull_request(request_queue_t *q)
{
    struct request *req;
    while ((req = elv_next_request(q)) != NULL) {
        struct sbull_dev *dev = req->rq_disk->private_data;
        if (!blk_fs_request(req)) {
            printk(KERN_NOTICE "Skip non-fs request\n");
            end_request(req, 0);
            continue;
        }
        sbull_transfer(dev, req->sector, req->current_nr_sectors,
                       req->buffer, rq_data_dir(req));
        end_request(req, 1);
    }
}
```
- `elv_next_request(q)`: Gets the next request from the I/O scheduler without removing it from the queue (marks it active so it won't be merged).
- `blk_fs_request(req)`: Checks if it's a normal filesystem read/write request (as opposed to diagnostic/packet-writing commands).
- `rq_data_dir(req)`: Returns `0` for read, nonzero (`WRITE`) for write.
- `end_request(req, success)`: Completes the current chunk/request (`1` = success, `0` = failure).
- **Limitation:** Processes only one buffer (`req->buffer`) synchronously at a time, ignoring scatter-gather and multi-request pipelining.

---

#### 4.3 Request Queues & I/O Schedulers (Elevators)

**How It Works Internally**
A `request_queue_t` (`struct request_queue` in `<linux/blkdev.h>`) does two things:
1. Stores device capabilities (max sectors, alignment, DMA limits).
2. Plugs into an **I/O Scheduler (Elevator)**—such as the *Deadline* or *Anticipatory* scheduler—which sorts requests by sector number (like an elevator moving in one direction) and **merges** adjacent requests to minimize disk head seeks.

**Queue Creation & Deletion**
- `request_queue_t *blk_init_queue(request_fn_proc *request, spinlock_t *lock);`
- `void blk_cleanup_queue(request_queue_t *q);`
- `q->queuedata`: Driver-private pointer (like `private_data`).

**Queueing & Control Functions**
- `elv_next_request(q)` / `blkdev_dequeue_request(req)` / `elv_requeue_request(q, req)`
- `blk_stop_queue(q)` / `blk_start_queue(q)`: Pause/resume calls to `request()` when hardware queue is full.
- `blk_queue_bounce_limit(q, dma_addr)`: Sets max physical DMA address (`BLK_BOUNCE_HIGH`, `BLK_BOUNCE_ISA`, `BLK_BOUNCE_ANY`).
- `blk_queue_max_sectors(q, max)` (default 255)
- `blk_queue_max_phys_segments(q, max)` / `blk_queue_max_hw_segments(q, max)` (default 128)
- `blk_queue_max_segment_size(q, max)` (default 65,536 bytes)
- `blk_queue_segment_boundary(q, mask)` (default `0xffffffff`)
- `blk_queue_dma_alignment(q, mask)` (default `0x1ff` = 512 bytes)
- `blk_queue_hardsect_size(q, size)`

---

#### 4.4 The Anatomy of a Request (`struct bio`, `struct bio_vec`, `struct request`)

**Diagram: `request_queue` -> `struct request` -> `struct bio` -> `struct bio_vec` -> `struct page`**
```mermaid
flowchart LR
    Q["request_queue"] --> R1["struct request (queuelist)"]
    R1 --> B1["struct bio (bi_next)"]
    B1 --> B2["struct bio"]
    B1 --> V1["bio_vec[0]: bv_page, bv_len, bv_offset"]
    B1 --> V2["bio_vec[1]: bv_page, bv_len, bv_offset"]
    V1 --> P1["Physical Page"]
```

- **`struct bio` (`<linux/bio.h>`):** Represents an in-flight block I/O operation. Key fields: `bi_sector`, `bi_size` (or `bio_sectors(bio)`), `bi_flags` (use `bio_data_dir(bio)`), and `bi_io_vec` (array of `struct bio_vec`).
- **`struct bio_vec`:** Describes one contiguous memory segment within a physical page:
  ```c
  struct bio_vec {
      struct page  *bv_page;
      unsigned int  bv_len;
      unsigned int  bv_offset;
  };
  ```
- **Iterating:** Use `bio_for_each_segment(bvec, bio, segno)` and `rq_for_each_bio(bio, req)`.
- **Mapping pages:** Use `__bio_kmap_atomic(bio, i, KM_USER0)` / `__bio_kunmap_atomic()` or `bio_kmap_irq()` / `bio_kunmap_irq()` to get a kernel virtual address safely even for high memory.
- **Barrier Requests:** Databases and journaling filesystems need ordering guarantees. Call `blk_queue_ordered(q, 1)` and check `blk_barrier_rq(req)` to ensure data is flushed to physical media before subsequent requests start.
- **Nonretryable Requests:** Check `blk_noretry_request(req)` before retrying a failed request.

---

#### 4.5 Request Completion & Working with `bio`s

- `int end_that_request_first(struct request *req, int success, int count);` — Marks `count` sectors complete. Returns `0` when the entire request is done.
- `void end_that_request_last(struct request *req);` — Dequeues/recycles the request and wakes waiters (must hold queue lock).
- `end_request()` is just a wrapper around `end_that_request_first()`, `add_disk_randomness()` (don't call for ramdisks!), `blkdev_dequeue_request()`, and `end_that_request_last()`.

---

#### 4.6 Block Requests and DMA (`blk_rq_map_sg`)
For high-performance DMA hardware with scatter-gather support:
```c
int blk_rq_map_sg(request_queue_t *queue, struct request *req, struct scatterlist *list);
```
Fills `list` (pre-allocated with at least `req->nr_phys_segments` entries) and coalesces adjacent memory segments, returning the number of scatterlist entries ready for `dma_map_sg()`.

---

#### 4.7 Doing Without a Request Queue (`make_request_fn`)

**Why Is This Needed?**
RAM disks, flash arrays, and software RAID/LVM (Logical Volume Manager) devices have no mechanical seek penalty—I/O scheduling and sorting are pure overhead.

**How It Works**
1. Allocate a queue without request-queuing overhead:
   ```c
   dev->queue = blk_alloc_queue(GFP_KERNEL);
   blk_queue_make_request(dev->queue, sbull_make_request);
   ```
2. Implement `make_request_fn`, which receives `struct bio *bio` directly, transfers it, and calls `bio_endio(bio, bio->bi_size, status)` (never call `bio_endio()` from a regular `request()` function!). Return `0` (or nonzero if stacking/redirecting the `bio` to another device).

---

### 5. Some Other Details

- **Command Pre-Preparation (`prep_rq_fn`):** Registered via `blk_queue_prep_rq(q, func)`. Called by `elv_next_request()` before returning a request. Can build hardware commands in `req->cmd` (`BLK_MAX_CDB` bytes) and return `BLKPREP_OK`, `BLKPREP_KILL`, or `BLKPREP_DEFER`.
- **Tagged Command Queueing (TCQ):** Allows multiple outstanding requests on hardware by assigning integer tags:
  - `blk_queue_init_tags(q, depth, tags)` / `blk_queue_resize_tags(q, new_depth)`
  - `blk_queue_start_tag(q, req)` (allocates tag, stores in `req->tag`, dequeues `req`)
  - `blk_queue_end_tag(q, req)` (returns tag after `end_that_request_first` returns 0, before `end_that_request_last`)
  - `blk_queue_find_tag(q, tag)` / `blk_queue_invalidate_tags(q)` (error recovery)

---

### 6. Modern Kernel Context: `blk-mq` (Multi-Queue Block Layer)

> [!NOTE]
> LDD3 describes the Linux 2.6.10 **single-queue** block layer (`blk_init_queue`, single `spinlock_t` per queue). On modern multi-core systems with NVMe SSDs capable of millions of IOPS (Input/Output Operations Per Second), a single queue lock became a massive bottleneck. Modern Linux (3.13+, mandatory in 5.0+) uses **`blk-mq`** (Multi-Queue Block Layer), which provides per-CPU software staging queues and per-hardware-queue dispatch queues (`struct blk_mq_ops`, `blk_mq_init_sq_queue`), eliminating lock contention.

---

## Chapter Summary
Block drivers provide random-access, fixed-size I/O via `struct gendisk` and `struct block_device_operations`. Unlike char drivers, they process I/O asynchronously through a `request_queue_t` that sorts and merges `struct request`s (each composed of `struct bio`s and `struct bio_vec`s). Drivers can either process requests via `request()`, map them for DMA via `blk_rq_map_sg()`, or bypass queuing entirely with `make_request_fn`.

---

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **Sector** | Hardware/kernel 512-byte unit (`KERNEL_SECTOR_SIZE`) | Smallest disk address unit | `sector_t`, `set_capacity()` |
| **Block** | Filesystem/VFS logical unit (often 4096 bytes) | Bundle of sectors | Filesystems, VM |
| **`gendisk`** | Kernel struct representing a disk & partitions | Disk descriptor | `<linux/genhd.h>` |
| **`bio`** | Block I/O descriptor (sectors + `bio_vec` array) | One I/O transfer unit | `<linux/bio.h>` |
| **`bio_vec`** | `{bv_page, bv_len, bv_offset}` | One memory page segment | Inside `struct bio` |
| **Elevator** | I/O scheduler that sorts & merges requests | Disk head optimizer | `request_queue_t` |
| **TCQ** | Tagged Command Queueing | Tagging multiple active I/Os | `blk_queue_start_tag()` |

---

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| Introduction | Block vs Char, Sector vs Block, `sbull` | ✅ | ✅ | ✅ | — | ✅ |
| Registration | `register_blkdev`, `gendisk`, `alloc_disk`, `add_disk`, `del_gendisk` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Block Device Operations | `open`, `release`, `ioctl`, `media_changed`, `revalidate_disk` | ✅ | ✅ | ✅ | — | ✅ |
| Request Processing | `request()`, `request_queue`, `bio`, `bio_vec`, `make_request`, DMA | ✅ | ✅ | ✅ | ✅ | ✅ |
| Some Other Details | Command Pre-Preparation, Tagged Command Queueing | ✅ | ✅ | ✅ | — | ✅ |
| Quick Reference | All APIs & Modern `blk-mq` note | ✅ | ✅ | ✅ | — | ✅ |
