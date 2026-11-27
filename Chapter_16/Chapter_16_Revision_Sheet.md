# Chapter 16 Quick Revision Sheet — Block Drivers

## Key Definitions (One-Liners)
- **Sector:** Smallest hardware-addressable unit; kernel always uses **512-byte** sectors (`sector_t`).
- **Block:** Filesystem/VFS logical unit (typically 4096 bytes).
- **`struct gendisk`:** Kernel representation of a disk device and its partitions.
- **`struct bio`:** Low-level descriptor of a block I/O transfer (sectors + `bio_vec` array).
- **`struct bio_vec`:** `{struct page *bv_page, unsigned int bv_len, unsigned int bv_offset}`.
- **Elevator (I/O Scheduler):** Sorts and merges requests on a `request_queue_t` to minimize disk seeks.

## Important APIs
| API | Purpose | Return / Notes |
|---|---|---|
| `register_blkdev(major, name)` | Register major number (optional in 2.6+) | Major # or `< 0` |
| `alloc_disk(minors)` | Allocate `struct gendisk` | `struct gendisk *` |
| `add_disk(gd)` | Make disk **live** (call LAST!) | `void` |
| `del_gendisk(gd)` | Remove disk & drop refcount | `void` |
| `set_capacity(gd, sectors)` | Set size in 512-byte sectors | `void` |
| `blk_init_queue(fn, lock)` | Create queue with `request()` & spinlock | `request_queue_t *` |
| `blk_cleanup_queue(q)` | Free request queue | `void` |
| `elv_next_request(q)` | Peek next request (does not dequeue) | `struct request *` |
| `blkdev_dequeue_request(req)` | Remove request from queue | `void` |
| `end_that_request_first(req, ok, n)` | Complete `n` sectors | `0` when request done |
| `end_that_request_last(req)` | Recycle request & wake waiters | `void` (hold queue lock) |
| `blk_rq_map_sg(q, req, sg)` | Map request segments for DMA | `#` of `scatterlist` entries |
| `blk_alloc_queue(gfp)` | Alloc queue for `make_request_fn` | `request_queue_t *` |
| `blk_queue_make_request(q, fn)` | Bypass elevator; receive `bio` directly | `void` |
| `bio_endio(bio, bytes, err)` | Complete `bio` in `make_request_fn` | `void` |

## Important Data Structures
- **`struct block_device_operations`:** `open`, `release`, `ioctl` (modern: `getgeo`), `media_changed`, `revalidate_disk`, `owner`. (No `read`/`write`!)
- **`struct gendisk`:** `major`, `first_minor`, `minors`, `disk_name`, `fops`, `queue`, `flags`, `capacity`, `private_data`.
- **`struct request`:** `queuelist`, `bio`, `buffer`, `sector`, `nr_phys_segments`.

## Important Workflows
1. **Driver Init:** `register_blkdev()` -> `spin_lock_init()` -> `blk_init_queue()` -> `blk_queue_hardsect_size()` -> `alloc_disk()` -> `set_capacity()` -> `add_disk()`.
2. **Request Processing:** `elv_next_request()` -> check `blk_fs_request()` -> `rq_for_each_bio()` -> `bio_for_each_segment()` -> `end_that_request_first()` -> `blkdev_dequeue_request()` -> `end_that_request_last()`.

## Critical Concepts
- `request()` runs in **atomic context** with queue spinlock held (never sleep).
- Always scale 512-byte kernel sectors if hardware sector size != 512.
- Modern Linux uses **`blk-mq`** (per-CPU + per-HW queues) instead of LDD3's single-queue lock.

## Chapter at a Glance
```mermaid
flowchart LR
    VFS["VFS / Page Cache"] --> BIO["struct bio + bio_vec"]
    BIO --> Q{"Queue Mode?"}
    Q -->|"Standard"| RQ["request_queue (Elevator)"] --> REQ["request() / blk_rq_map_sg()"]
    Q -->|"No-Queue"| MR["make_request_fn()"] --> BE["bio_endio()"]
```
