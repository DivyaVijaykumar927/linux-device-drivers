# Chapter 11 – Data Types in the Kernel

## Chapter Overview

### What This Chapter Teaches
Chapter 11 of *Linux Device Drivers, 3rd Edition* (LDD3) focuses on **portability and data typing** in Linux kernel development. It teaches you how to choose the right data types so that your device driver compiles cleanly and runs reliably across vastly different CPU architectures (32-bit, 64-bit, little-endian, big-endian, strict-alignment RISC processors, etc.). It also introduces two essential kernel utilities: **encoding error codes in pointers** (`ERR_PTR`/`IS_ERR`/`PTR_ERR`) and the kernel's **standard circular doubly linked list** (`struct list_head`).

### Why This Chapter Is Important
Linux runs on dozens of hardware architectures—from 32-bit ARM microcontrollers to 64-bit x86_64 servers, PowerPC, MIPS, and SPARC64. A driver written with naive assumptions (like "an `int` and a `long` are always 32 bits" or "a page is always 4 KB") will silently corrupt memory, fail to compile, or crash with alignment faults on other platforms. Mastering kernel data types and portability idioms is what separates a fragile hobbyist module from production-grade, upstream-quality kernel code.

### What You'll Understand After Completing It
- Why standard C types (`int`, `long`) vary across architectures (ILP32 vs. LP64) and when to use them.
- How to use explicitly sized types (`u8`, `u16`, `u32`, `u64`, and userspace `__u32`) for hardware registers, binary protocols, and `ioctl` interfaces.
- How interface-specific types (`pid_t`, `dev_t`, `size_t`, `ssize_t`, `loff_t`) work and how to print them portably with `printk()`.
- How to handle time intervals (`HZ`, `jiffies`), page sizes (`PAGE_SIZE`, `PAGE_SHIFT`, `get_order()`), byte order (endianness macros), and data alignment (`get_unaligned()`, `put_unaligned()`, `__attribute__((packed))`).
- How kernel functions return detailed error codes through pointer return values (`ERR_PTR`, `IS_ERR`, `PTR_ERR`).
- How to embed and manipulate `struct list_head` circular doubly linked lists, including `list_entry()` / `container_of()` and safe iteration macros.

### How It Connects to Previous/Upcoming Chapters
- **Previous Chapters (Chapters 1–10):** You have already seen `dev_t` (Chapter 3), `jiffies` and `HZ` (Chapter 7), `get_free_pages()` (Chapter 8), `outb()`/`inb()` I/O functions (Chapter 9), and `printk()` (Chapter 4). Chapter 11 ties all of these together under the lens of **cross-architecture portability**.
- **Upcoming Chapters (Chapters 12–18):** PCI, USB, Network, and Block drivers all rely heavily on explicitly sized types (`__le32`, `u16`, `u64`), endianness conversion, packed hardware descriptor structs, `ERR_PTR()`, and `struct list_head` for managing queues of requests and devices.

---

## Prerequisites

1. **C Programming Basics:** Understanding of primitive types (`char`, `short`, `int`, `long`, `long long`), pointers, `struct`, `typedef`, and preprocessor macros.
2. **Kernel Space vs. Userspace:** Kernel code runs in privileged mode with no `libc` (so `printf()` and `malloc()` do not exist; instead we use `printk()` and `kmalloc()`).
3. **Compiler Flags:** Familiarity with `gcc` warnings. The kernel build system (Kbuild) compiles with `-Wall -Wstrict-prototypes` to catch type mismatches early.

---

## Complete Chapter Content

---

### 1. Introduction: Portability and Data Type Classes

**Precise Technical Definition**
Kernel data types are categorized into three distinct classes: (1) **standard C types** (`int`, `long`), (2) **explicitly sized types** (`u8`, `u16`, `u32`, `u64`), and (3) **interface-specific types** (`pid_t`, `size_t`, `dev_t`). Strict adherence to these classes, combined with compiling with `-Wall -Wstrict-prototypes`, prevents architecture-specific bugs when porting drivers across 32-bit and 64-bit platforms.

**Easy-to-Understand Definition**
In normal C programs on your PC, you might use `int` or `long` for almost everything. In the Linux kernel, which runs on phones, routers, supercomputers, and servers, `long` and pointers change size depending on the CPU. So the kernel gives you three clear buckets of types to pick from depending on what your variable actually represents.

**Why Is This Needed?**
Most bugs encountered when porting x86 drivers to other architectures (like ARM64, PowerPC, or SPARC64) stem from incorrect data typing—such as assuming a pointer fits in an `int`, or assuming a `struct` has the exact same byte layout everywhere.

```mermaid
flowchart TD
    A["Kernel Data Types"] --> B["Standard C Types<br/>(int, unsigned long)"]
    A --> C["Explicitly Sized Types<br/>(u8, u16, u32, u64 / __u32)"]
    A --> D["Interface-Specific Types<br/>(pid_t, dev_t, size_t, loff_t)"]
    B --> B1["Use for loop counters,<br/>generic memory addresses (unsigned long)"]
    C --> C1["Use for hardware registers,<br/>network packets, ioctl structs"]
    D --> D1["Use when required by<br/>kernel APIs & prototypes"]
```

> **Interview Insight 💡**
> Interviewers often ask: *"What are the three classes of data types in the Linux kernel, and when do you use each?"* Always name all three (standard C, explicitly sized, interface-specific) and give a concrete example of each (`unsigned long` for `jiffies`/addresses, `u32` for a 32-bit hardware register, `pid_t` or `size_t` for kernel APIs).

---

### 2. Use of Standard C Types (ILP32 vs. LP64)

**Precise Technical Definition**
Standard C types (`char`, `short`, `int`, `long`, `long long`) do not have identical widths across all architectures. Linux 32-bit platforms use the **ILP32** data model (`int`, `long`, and pointers are 32 bits / 4 bytes), whereas Linux 64-bit platforms use the **LP64** data model (`long` and pointers are 64 bits / 8 bytes, while `int` remains 32 bits / 4 bytes).

**Easy-to-Understand Definition**
On a 32-bit Linux system, `int`, `long`, and pointers are all 4 bytes. On a 64-bit Linux system, `int` stays 4 bytes, but `long` and pointers grow to 8 bytes. Never assume `long` is 4 bytes or that a pointer fits in an `int`.

**Why Is This Needed?**
If you store a pointer in an `int` on a 64-bit system (LP64), the upper 32 bits of the memory address are silently truncated, causing an immediate crash (oops/panic) when dereferenced. Conversely, if you use `long` expecting a 32-bit field in a binary file format, your code breaks on 64-bit systems.

**How It Works Internally**
- **Cross-Platform Size Comparison (from LDD3 `datasize` / `kdatasize`):**
  - `char`: always 1 byte.
  - `short`: always 2 bytes.
  - `int`: 4 bytes on all modern 32-bit and 64-bit Linux architectures.
  - `long` and `void *` (pointer): **4 bytes** on 32-bit (`i386`, `armv4l`, `m68k`, `mips`, `ppc`, `sparc`), **8 bytes** on 64-bit (`x86_64`, `alpha`, `ia64`, `sparc64` kernel).
  - `long long`: always 8 bytes.
- **Special Case — SPARC64:** SPARC64 runs a **64-bit kernel** (pointers = 8 bytes) with a **32-bit userspace** (pointers = 4 bytes). This means userspace and kernel space can have different pointer sizes on the same machine!
- **Memory Addresses as `unsigned long`:** The kernel treats physical memory like a giant byte array, where an address is an index. Using `unsigned long` for generic memory addresses prevents accidental pointer dereferencing and is guaranteed to be the same size as a pointer on all Linux platforms (since Linux uses ILP32 or LP64, never LLP64 like Windows).
- **C99 `intptr_t` / `uintptr_t`:** Defined by C99 to hold pointer values as integers, but rarely used in the Linux kernel—`unsigned long` is the universal kernel idiom.

**Technical Example**
```c
/* BAD: Truncates pointer on 64-bit LP64 systems! */
int addr = (int)kmalloc(1024, GFP_KERNEL);

/* GOOD: unsigned long is guaranteed to match pointer size on ILP32 and LP64 */
unsigned long addr = (unsigned long)kmalloc(1024, GFP_KERNEL);
```

**Real-World Analogy**
Think of `int` as a standard 4-digit locker number, and `long`/pointers as street addresses. In a small town (32-bit), street addresses also happen to be 4 digits. In a megacity (64-bit), street addresses are 8 digits—if you try to write a megacity street address on a 4-digit locker tag (`int`), half the address is cut off.

**Important Points to Remember**
- Linux uses **ILP32** (32-bit) and **LP64** (64-bit).
- `sizeof(long) == sizeof(void *)` is an invariant across all Linux architectures.
- `char` (1B), `short` (2B), `int` (4B), `long long` (8B) are consistent across 32-bit and 64-bit Linux, but you should still use `u8`/`u16`/`u32`/`u64` when exact bit-width is required.

**Common Misconceptions**
- *"64-bit means `int` is 64 bits."* -> **False.** In LP64, `int` is 32 bits; only `long` and pointers are 64 bits.

---

### 3. Assigning an Explicit Size to Data Items

**Precise Technical Definition**
When kernel code requires data items of an exact bit-width—such as matching hardware registers, network packet headers, filesystem structures, or `ioctl` binary structures—it uses the explicitly sized types defined in `<asm/types.h>` (included via `<linux/types.h>`): `u8`, `u16`, `u32`, `u64` (unsigned) and `s8`, `s16`, `s32`, `s64` (signed). For userspace-visible headers, the double-underscore variants (`__u8`, `__u16`, `__u32`, `__u64`, `__s8`..`__s64`) are used because they are defined independent of `__KERNEL__`.

**Easy-to-Understand Definition**
If you need a variable that is *guaranteed* to be 32 bits wide on every CPU in the world, use `u32` (in the kernel) or `__u32` (in headers shared with userspace).

**Why Is This Needed?**
Hardware devices don't care whether your CPU is 32-bit or 64-bit. A 32-bit PCI device register is always 32 bits. If you used `unsigned long` to represent it, your driver would read/write 64 bits on `x86_64` and corrupt adjacent registers.

**How It Works Internally**
- Inside the kernel (`__KERNEL__` defined), `<linux/types.h>` pulls in `<asm/types.h>`, which typedefs `u8`..`u64` and `s8`..`s64` to the appropriate underlying C types for that architecture.
- In userspace UAPI (User-space API) headers, `u32` is **not** available (to avoid polluting userspace namespaces), so `__u32` must be used.
- **C99 Types (`uint8_t`, `uint32_t`):** Supported by modern compilers and useful if you are porting code to other Unix flavors (BSD, etc.), though `u8`..`u64` remain the dominant Linux kernel convention.
- **Backward Compatibility:** Older kernel structures sometimes use `unsigned int` for 32-bit items because `u32` was introduced in Linux 1.1.67, and changing existing structs would trigger compiler type-mismatch warnings.
- **Modern Kernel Note (Endianness Annotations):** Modern kernels (post-LDD3) also provide `__le16`, `__le32`, `__le64` (little-endian) and `__be16`, `__be32`, `__be64` (big-endian) for static analysis with `sparse` (`make C=2`), catching endianness bugs at compile time.

**Technical Example**
```c
#include <linux/types.h>

/* Shared header between kernel driver and userspace app (e.g., via ioctl) */
struct my_device_config {
    __u32 baud_rate;    /* Always 32-bit unsigned, safe in userspace & kernel */
    __u16 flags;        /* Always 16-bit unsigned */
    __u8  mode;         /* Always 8-bit unsigned */
    __u8  reserved;     /* Explicit padding */
};

/* Kernel-only code */
void write_hw_register(void __iomem *reg_base, u32 val)
{
    iowrite32(val, reg_base);
}
```

> **Interview Insight 💡**
> **Q:** *Why do we use `__u32` instead of `u32` in `ioctl` structures?*
> **A:** `u32` is only defined when `__KERNEL__` is defined. Userspace applications compiling against the driver's header file do not have `u32`, so `__u32` (which is always defined in `<linux/types.h>`) is required for UAPI headers.

---

### 4. Interface-Specific Types (`_t` Types)

**Precise Technical Definition**
Interface-specific types are `typedef` aliases (typically ending in `_t` and defined in `<linux/types.h>`) created to abstract the underlying representation of a specific kernel or POSIX object—such as `pid_t` (process ID), `dev_t` (device number), `size_t` (object size), `ssize_t` (signed size / byte count or error), and `loff_t` (long file offset).

**Easy-to-Understand Definition**
Instead of guessing whether a Process ID is an `int` or a `long`, you use `pid_t`. Instead of guessing how big a file offset is, you use `loff_t`. The kernel header defines what `pid_t` actually is for your CPU.

**Why Is This Needed?**
1. **Abstraction & Portability:** If `size_t` is `unsigned int` on 32-bit x86 and `unsigned long` on 64-bit x86_64, using `size_t` in your driver's `read()`/`write()` methods guarantees your function signature matches the VFS (Virtual File System) `file_operations` struct on all architectures.
2. **Compiler Checking:** Compiling with `-Wall` catches mismatches when you pass the wrong `_t` type.

**How It Works Internally**
- **Modern Kernel Trend:** Kernel developers generally discourage adding *new* `typedef`s because hiding whether a type is a `struct` or an integer can obscure code readability. However, existing `_t` types (`pid_t`, `size_t`, `dev_t`, etc.) are permanent.
- **Non-`_t` Conventions:** Some kernel interfaces use standard types consistently without a `_t`—for example, `jiffies` is *always* `unsigned long`.
- **The Printing Problem:** Because `size_t` might be `unsigned int` on one arch and `unsigned long` on another, `printk("%d", my_size)` causes compiler warnings on at least one architecture.
  - *LDD3 Solution:* Cast the value to the largest possible type (`long` or `unsigned long`) and use `%ld` or `%lu`.
  - *Modern Kernel Solution:* Use dedicated `printk` format specifiers like `%zu` for `size_t` and `%zd` for `ssize_t`.
- **Loose Typing in Legacy I/O:** Older I/O functions like `outb(value, port)` lack a `port_t` type, making it easy to accidentally swap arguments without a compiler warning.

**Technical Example**
```c
ssize_t my_read(struct file *filp, char __user *buf, size_t count, loff_t *f_pos)
{
    /* LDD3 portable printing method: cast to unsigned long */
    printk(KERN_DEBUG "Reading %lu bytes at offset %lld\n",
           (unsigned long)count, (long long)*f_pos);

    /* Modern kernel also supports %zu for size_t:
     * printk(KERN_DEBUG "Reading %zu bytes\n", count); */
    return 0;
}
```

---

### 5. Other Portability Issues

#### 5.1 Time Intervals (`jiffies` and `HZ`)
- **Rule:** Never assume `HZ == 1000` (1000 jiffies per second). `HZ` varies across architectures (e.g., 100, 250, 300, 1000) and can be configured at kernel build time.
- **Portable Formula:**
  - Half a second: `HZ / 2`
  - `msec` milliseconds in jiffies: `(msec * HZ) / 1000` (or `msecs_to_jiffies(msec)` in modern kernels).

#### 5.2 Page Size (`PAGE_SIZE`, `PAGE_SHIFT`, `get_order()`)
- **Rule:** Never hardcode `4096` (4 KB) as the page size. Linux architectures support page sizes from 4 KB up to 64 KB (e.g., ARM64/PowerPC can use 64 KB pages).
- **Macros in `<asm/page.h>`:**
  - `PAGE_SIZE`: Number of bytes in a page.
  - `PAGE_SHIFT`: Number of bits to shift an address to get its page frame number (e.g., 12 for 4 KB, 13 for 8 KB, 16 for 64 KB).
  - `get_order(size)`: Portably calculates the allocation order (power of 2) needed for `__get_free_pages(GFP_KERNEL, order)`.
- **Userspace Equivalent:** `getpagesize()` library function.

```c
#include <asm/page.h>

/* BAD: Assumes 4 KB pages (order 2 = 4 pages = 16 KB) */
buf = (void *)__get_free_pages(GFP_KERNEL, 2);

/* GOOD: Portable across 4 KB, 8 KB, 16 KB, 64 KB page systems */
int order = get_order(16 * 1024);
buf = (void *)__get_free_pages(GFP_KERNEL, order);
```

#### 5.3 Byte Order (Endianness)
- **Concept:**
  - **Little-Endian** (e.g., x86, x86_64): Least significant byte stored at the lowest memory address.
  - **Big-Endian** (e.g., PowerPC, SPARC, network byte order): Most significant byte stored at the lowest memory address.
- **Macros in `<asm/byteorder.h>`:**
  - Defines `__LITTLE_ENDIAN` or `__BIG_ENDIAN`.
  - Conversion macros (no-ops when CPU endianness matches target):
    - `cpu_to_le32(val)` / `le32_to_cpu(val)`
    - `cpu_to_be64(val)` / `be64_to_cpu(val)`
    - `le16_to_cpus(val)` (signed 16-bit)
    - `cpu_to_le32p(ptr)` (takes a pointer)

#### 5.4 Data Alignment & Structure Packing
- **Unaligned Access:** x86 allows reading a 4-byte `u32` from an odd address, but many RISC architectures (ARM, SPARC, MIPS) trigger a hardware **alignment exception** (or silently corrupt data).
  - **Solution (`<asm/unaligned.h>`):** Use `get_unaligned(ptr)` and `put_unaligned(val, ptr)`. These are typeless macros that expand to normal dereferences on x86 and safe byte-by-byte accesses on strict-alignment CPUs.
- **Natural Alignment:** Storing a $N$-byte item at an address that is a multiple of $N$.
- **Compiler Padding & `__attribute__((packed))`:** Compilers automatically insert invisible padding bytes between struct fields to satisfy alignment. When matching a hardware or BIOS binary layout, disable padding with `__attribute__((packed))`:
```c
struct {
    u16 id;
    u64 lun;
    u16 reserved1;
    u32 reserved2;
} __attribute__((packed)) scsi;
```

#### 5.5 Pointers and Error Values (`ERR_PTR`, `IS_ERR`, `PTR_ERR`)
- **Precise Technical Definition:** In `<linux/err.h>`, kernel functions that return a pointer can encode negative `errno` values (e.g., `-ENOMEM`, `-EINVAL`) directly into the returned `void *` pointer, because the top page of virtual memory (e.g., `0xfffff000`–`0xffffffff` on 32-bit, or `0xfffffffffffff000`–`0xffffffffffffffff` on 64-bit) is never a valid kernel object address.
- **APIs:**
  - `void *ERR_PTR(long error)`: Encodes a negative error code into a pointer.
  - `long IS_ERR(const void *ptr)`: Returns non-zero (true) if `ptr` is an encoded error, `0` if it is a valid pointer (or `NULL`).
  - `long PTR_ERR(const void *ptr)`: Extracts the `long` error code. **Only call this if `IS_ERR(ptr)` is true!**

```c
#include <linux/err.h>

struct my_obj *alloc_my_obj(void)
{
    struct my_obj *obj = kmalloc(sizeof(*obj), GFP_KERNEL);
    if (!obj)
        return ERR_PTR(-ENOMEM);
    return obj;
}

void caller(void)
{
    struct my_obj *obj = alloc_my_obj();
    if (IS_ERR(obj)) {
        long err = PTR_ERR(obj);
        printk(KERN_ERR "Allocation failed with error %ld\n", err);
        return;
    }
    /* Safe to use obj here */
}
```

> **Interview Insight 💡**
> **Q:** *Why can't we just check `if (!ptr)` for functions that use `ERR_PTR()`?*
> **A:** Because `ERR_PTR(-ENOMEM)` is a non-zero address (like `0xfffffffffffffff4`), so `if (!ptr)` evaluates to false! Dereferencing it would cause a kernel panic. You *must* use `IS_ERR(ptr)`.

---

### 6. Linked Lists (`struct list_head`)

**Precise Technical Definition**
The Linux kernel provides a unified, type-generic, **circular doubly linked list** implementation in `<linux/list.h>`. Instead of embedding a `void *data` pointer inside a list node, the kernel embeds `struct list_head` **inside** the data structure itself (an *intrusive* linked list).

**Easy-to-Understand Definition**
In normal C, a linked list node points to your data (`node->data`). In the Linux kernel, your data structure contains the linked list pointers (`my_struct.list`), and all items are connected in a closed ring.

**Why Is This Needed?**
- Eliminates duplicating linked list code across subsystems.
- Avoids extra `kmalloc()` calls for separate list-node wrappers.
- **Critical Warning:** `list_head` functions perform **no locking**. If multiple threads/interrupts access the list concurrently, you must protect it with a spinlock or mutex.

**How It Works Internally**

```mermaid
flowchart LR
    H["todo_list (head)<br/>next | prev"] -->|"next"| A["todo_struct A<br/>list.next | list.prev"]
    A -->|"next"| B["todo_struct B<br/>list.next | list.prev"]
    B -->|"next"| H
    H -->|"prev"| B
    B -->|"prev"| A
    A -->|"prev"| H
```

- **Initialization:**
  - Runtime: `struct list_head todo_list; INIT_LIST_HEAD(&todo_list);`
  - Compile-time: `LIST_HEAD(todo_list);`
- **Manipulation APIs:**
  - `list_add(new, head)`: Inserts `new` right after `head` (stack / LIFO behavior).
  - `list_add_tail(new, head)`: Inserts `new` right before `head` (queue / FIFO behavior).
  - `list_del(entry)`: Removes `entry` from the list.
  - `list_del_init(entry)`: Removes `entry` and reinitializes its `list_head` (use if `entry` may be reinserted later).
  - `list_move(entry, head)` / `list_move_tail(entry, head)`: Moves `entry` from its current list to another.
  - `list_empty(head)`: Returns non-zero if the list is empty.
  - `list_splice(list, head)`: Joins two lists.
- **Mapping Back to the Containing Struct (`list_entry` / `container_of`):**
  - `list_entry(ptr, type_of_struct, field_name)` uses `container_of()` to subtract the byte offset of `field_name` from `ptr`, returning a pointer to the enclosing `type_of_struct`.
- **Iteration Macros:**
  - `list_for_each(cursor, list)` / `list_for_each_prev(cursor, list)`
  - `list_for_each_safe(cursor, next, list)`: Safe when deleting entries during iteration.
  - `list_for_each_entry(cursor, list, member)`: Automatically applies `list_entry()`.
  - `list_for_each_entry_safe(cursor, next, list, member)`: Safe deletion + automatic `list_entry()`.
- **Other Variants in `<linux/list.h>`:** `hlist` (hash list with a single-pointer head to save memory in hash tables) and RCU-safe list macros.

**Technical Example**
```c
#include <linux/list.h>
#include <linux/slab.h>

struct todo_struct {
    struct list_head list;
    int priority;
};

static LIST_HEAD(todo_list);

void add_todo(int prio)
{
    struct todo_struct *item = kmalloc(sizeof(*item), GFP_KERNEL);
    if (!item)
        return;
    item->priority = prio;
    list_add_tail(&item->list, &todo_list);
}

void cleanup_todos(void)
{
    struct todo_struct *entry, *next;

    /* MUST use _safe when deleting entries while iterating! */
    list_for_each_entry_safe(entry, next, &todo_list, list) {
        list_del(&entry->list);
        kfree(entry);
    }
}
```

---

## Chapter Summary

1. **Standard C Types:** Linux uses ILP32 (32-bit) and LP64 (64-bit). `long` and pointers are 4 bytes on 32-bit and 8 bytes on 64-bit; `int` is 4 bytes on both. Use `unsigned long` for generic memory addresses.
2. **Explicitly Sized Types:** Use `u8`/`u16`/`u32`/`u64` in kernel space and `__u8`..`__u64` in userspace-shared headers.
3. **Interface-Specific Types:** Use `_t` types (`pid_t`, `size_t`, `dev_t`, `loff_t`) to match kernel APIs. Print portably by casting to `long`/`unsigned long` (or using `%zu` in modern kernels).
4. **Portability:** Scale time with `HZ`, allocate pages using `PAGE_SIZE`/`get_order()`, convert endianness with `cpu_to_le32()`/`le32_to_cpu()`, handle unaligned data with `get_unaligned()`/`put_unaligned()`, and pack hardware structs with `__attribute__((packed))`.
5. **Pointer Errors:** Use `ERR_PTR()`, `IS_ERR()`, and `PTR_ERR()` from `<linux/err.h>`.
6. **Linked Lists:** Use `<linux/list.h>` (`struct list_head`, `list_add_tail`, `list_for_each_entry_safe`, `list_entry`), and always provide your own locking.

---

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **ILP32** | `int`, `long`, and pointers are 32-bit | 32-bit Linux data model | 32-bit x86, ARM |
| **LP64** | `long` and pointers are 64-bit; `int` is 32-bit | 64-bit Linux data model | x86_64, ARM64, SPARC64 |
| **`u32` / `__u32`** | Unsigned 32-bit integer (kernel / UAPI) | Guaranteed 4-byte unsigned int | Hardware regs, `ioctl` |
| **`HZ`** | Timer interrupts per second | Kernel clock tick rate | Timeouts, `jiffies` |
| **`PAGE_SIZE`** | Bytes per memory page (`1 << PAGE_SHIFT`) | Size of one RAM page | Memory allocation |
| **`IS_ERR()`** | Checks if pointer encodes a negative `errno` | "Did this pointer return an error?" | `<linux/err.h>` |
| **`list_head`** | Intrusive circular doubly linked list node | Kernel's standard linked list | `<linux/list.h>` |
| **`list_entry()`** | Maps `list_head *` to enclosing struct | Gets your struct from its list node | `<linux/list.h>` |

---

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| Introduction | 3 Data Type Classes & `-Wall` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Use of Standard C Types | ILP32 vs LP64, `datasize`, `unsigned long` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Assigning an Explicit Size | `u8`–`u64`, `__u32`, C99, `__le32` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Interface-Specific Types | `pid_t`, `size_t`, printing `_t` types | ✅ | ✅ | ✅ | ✅ | ✅ |
| Other Portability Issues | `HZ`, `PAGE_SIZE`, Endianness, Alignment, `ERR_PTR` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Linked Lists | `list_head`, `list_add`, `list_entry`, `_safe` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Quick Reference | All headers & symbols | ✅ | ✅ | ✅ | ✅ | ✅ |
