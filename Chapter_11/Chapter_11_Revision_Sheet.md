# Chapter 11 Quick Revision Sheet — Data Types in the Kernel

## Key Definitions (One-Liners)
- **ILP32:** 32-bit Linux model where `int`, `long`, and pointers are 32 bits.
- **LP64:** 64-bit Linux model where `long` and pointers are 64 bits, and `int` is 32 bits.
- **`u8`/`u16`/`u32`/`u64`:** Kernel-only explicitly sized unsigned integer types.
- **`__u8`/`__u16`/`__u32`/`__u64`:** UAPI-safe explicitly sized unsigned types (usable in userspace).
- **`ERR_PTR(err)`:** Encodes a negative `errno` into a `void *` pointer.
- **`struct list_head`:** Intrusive circular doubly linked list node embedded inside structs.

## Important APIs
| API | Purpose | Header | Return Value |
|---|---|---|---|
| `get_order(size)` | Compute page allocation order | `<asm/page.h>` | `int` order |
| `cpu_to_le32(val)` / `le32_to_cpu(val)` | Convert CPU <-> Little-Endian | `<asm/byteorder.h>` | `u32` |
| `get_unaligned(ptr)` / `put_unaligned(v, p)` | Safe unaligned memory access | `<asm/unaligned.h>` | Value / void |
| `ERR_PTR(long err)` | Encode error in pointer | `<linux/err.h>` | `void *` |
| `IS_ERR(const void *ptr)` | Check if pointer is an error | `<linux/err.h>` | `long` (non-zero = error) |
| `PTR_ERR(const void *ptr)` | Extract `errno` from pointer | `<linux/err.h>` | `long` (negative errno) |
| `list_add(new, head)` | Insert after `head` (LIFO/stack) | `<linux/list.h>` | `void` |
| `list_add_tail(new, head)` | Insert before `head` (FIFO/queue) | `<linux/list.h>` | `void` |
| `list_del(entry)` / `list_del_init(entry)` | Remove entry from list | `<linux/list.h>` | `void` |
| `list_empty(head)` | Check if list is empty | `<linux/list.h>` | `int` (non-zero = empty) |
| `list_entry(ptr, type, member)` | Get enclosing struct pointer | `<linux/list.h>` | `type *` |

## Important Data Structures
- **`struct list_head`**: `{ struct list_head *next, *prev; }` — Embed inside your struct; initialize with `LIST_HEAD(name)` or `INIT_LIST_HEAD(&ptr)`.

## Important Workflows
1. **Printing `_t` types:** Cast to `(unsigned long)` or `(long long)` and use `%lu` / `%lld` (or `%zu` for `size_t` in modern kernels).
2. **Safe List Deletion:** Always use `list_for_each_entry_safe(pos, n, head, member)` and protect with a spinlock/mutex.
3. **Handling `ERR_PTR`:** Call `IS_ERR(ptr)` first; only call `PTR_ERR(ptr)` if `IS_ERR(ptr)` is true.

## Critical Concepts
- `sizeof(long) == sizeof(void *)` on all Linux architectures.
- Never hardcode `HZ = 1000` or `PAGE_SIZE = 4096`.
- Use `__attribute__((packed))` for hardware/BIOS structs.
- `<linux/list.h>` performs **no locking**.

## Chapter at a Glance
```mermaid
flowchart LR
    C11["Chapter 11: Kernel Data Types"] --> T["Type Classes"]
    C11 --> P["Portability"]
    C11 --> E["Pointer Errors"]
    C11 --> L["Linked Lists"]
    T --> T1["Standard C (ILP32/LP64)"]
    T --> T2["Explicit (u32 / __u32)"]
    T --> T3["Interface (_t types)"]
    P --> P1["HZ & jiffies"]
    P --> P2["PAGE_SIZE & get_order"]
    P --> P3["Endianness & Alignment"]
    E --> E1["ERR_PTR / IS_ERR / PTR_ERR"]
    L --> L1["list_head & list_entry"]
```
