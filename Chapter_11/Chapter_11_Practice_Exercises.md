# Chapter 11 Practice Exercises — Data Types in the Kernel

## Conceptual Questions
1. Explain the difference between **ILP32** and **LP64**. Which standard C types change size between 32-bit and 64-bit Linux?
2. Why does SPARC64 have 32-bit pointers in userspace and 64-bit pointers in kernel space? What problem does this create for `ioctl()`?
3. When should you use `u32` vs `__u32` vs `uint32_t`?
4. Why is `HZ` used instead of hardcoding `1000` when computing `jiffies` timeouts?

## Code-Based Questions
5. **Fix the Portability Bugs:** Identify and fix all 4 portability bugs in this snippet:
```c
struct hw_packet {
    int magic;          /* 4-byte hardware magic number */
    long timestamp;     /* 4-byte hardware timestamp */
    char flags;
    int length;         /* 4-byte hardware length */
} ;

void process_packet(void *raw_buf, size_t len)
{
    struct hw_packet *pkt = (struct hw_packet *)raw_buf;
    printk("Packet len: %d\n", len);
    if (pkt->magic == 0x12345678) {
        /* ... */
    }
}
```
6. **Linked List Implementation:** Write a small kernel snippet that defines a `struct sensor_node` with an `int id` and `struct list_head list`, adds 3 nodes to a `LIST_HEAD(sensor_list)` using `list_add_tail()`, and then safely frees all nodes.

## Debugging Exercises
7. **The `ERR_PTR` Crash:** A developer writes:
```c
struct clk *my_clk = clk_get(dev, "uart");
if (!my_clk) {
    return -ENODEV;
}
clk_enable(my_clk);
```
Why does this crash if `clk_get()` fails? How do you fix it?

8. **The `list_for_each_entry` Oops:** A developer writes:
```c
list_for_each_entry(item, &my_list, list) {
    list_del(&item->list);
    kfree(item);
}
```
What happens on the second iteration, and which macro fixes it?

## Practical Linux Exercises
9. Run `uname -m` and write a small userspace C program printing `sizeof(int)`, `sizeof(long)`, `sizeof(void *)`, and `getpagesize()`.
10. Inspect `<linux/list.h>` in your kernel headers (`/lib/modules/$(uname -r)/build/include/linux/list.h`) and locate the definition of `list_entry`.

---

## Solutions and Explanations

1. **ILP32 vs LP64:** In ILP32 (32-bit), `int`, `long`, and pointers are 32 bits. In LP64 (64-bit), `int` is 32 bits, while `long` and pointers are 64 bits.
2. **SPARC64:** SPARC64 runs a 64-bit kernel with a 32-bit userspace ABI. An `ioctl` struct containing a `long` or pointer will have different sizes in userspace (4 bytes) and kernel space (8 bytes), breaking `ioctl` unless fixed-width types (`__u32`, `__u64`) are used.
3. **`u32` vs `__u32` vs `uint32_t`:** Use `u32` in kernel-only code, `__u32` in UAPI headers shared with userspace, and `uint32_t` if porting to non-Linux Unix systems.
4. **`HZ`:** `HZ` varies by architecture and `.config` (e.g., 100, 250, 1000). Use `msecs_to_jiffies(ms)` or `(ms * HZ) / 1000`.
5. **Portability Fixes:**
   - Use `__le32` or `u32` instead of `int`/`long` for hardware fields (`long` becomes 8 bytes on 64-bit!).
   - Add `__attribute__((packed))` to prevent compiler padding between `flags` and `length`.
   - Use `le32_to_cpu(pkt->magic)` for endianness safety.
   - Print `size_t` with `(unsigned long)len` and `%lu` (or `%zu`).
6. **Linked List Snippet:**
```c
struct sensor_node {
    int id;
    struct list_head list;
};
static LIST_HEAD(sensor_list);

/* Freeing safely */
struct sensor_node *pos, *n;
list_for_each_entry_safe(pos, n, &sensor_list, list) {
    list_del(&pos->list);
    kfree(pos);
}
```
7. **`ERR_PTR` Fix:** `clk_get()` returns `ERR_PTR(-ENOENT)` on failure, which is non-NULL. Fix:
```c
if (IS_ERR(my_clk))
    return PTR_ERR(my_clk);
```
8. **`list_for_each_entry` Fix:** Calling `kfree(item)` frees `item->list.next` before the loop reads it. Use `list_for_each_entry_safe(item, next, &my_list, list)`.
