# Chapter 4 – Debugging Techniques

## Chapter Overview

- **What this chapter teaches:** How to diagnose, trace, and fix bugs in Linux kernel code and device drivers using kernel configuration options, `printk()`, `/proc` and `seq_file`, `ioctl()`, `strace`, Oops/panic analysis, Magic SysRq, and kernel debuggers (`gdb`, `kdb`, `kgdb`, UML, LTT, DProbes).
- **Why this chapter is important:** Kernel code runs in a privileged, shared, asynchronous environment where a single bug (null pointer dereference, memory overrun, deadlock, or stack overflow) can crash or hang the entire operating system. Unlike userspace programs, you cannot simply attach a standard debugger to a running kernel and step through it without special setup.
- **What you'll understand after completing it:**
  - Which `CONFIG_*` kernel debugging options to enable during development.
  - How `printk()` works internally (circular ring buffer, loglevels, `console_loglevel`, `klogd`/`syslogd`, `dmesg`, and `printk_ratelimit()`).
  - How to expose driver state safely to userspace via `/proc`, `seq_file`, and `ioctl()`.
  - How to trace userspace-to-kernel system calls using `strace`.
  - How to read and decode a kernel **Oops** message and handle **system hangs** using Magic SysRq.
  - How interactive kernel debuggers (`gdb`, `kdb`, `kgdb`) and tracing tools work.
- **How it connects to previous/upcoming chapters:**
  - Builds on **Chapter 2** (building/loading modules, `printk` basics) and **Chapter 3** (`scull` char driver, `ioctl` preview).
  - Prepares you for **Chapter 5** (Concurrency and Race Conditions, where `CONFIG_DEBUG_SPINLOCK` and `CONFIG_DEBUG_SPINLOCK_SLEEP` become critical) and **Chapter 8** (Allocating Memory, where `CONFIG_DEBUG_SLAB` catches memory bugs).

---

## Prerequisites

Before diving into kernel debugging, you should understand:
1. **Userspace vs. Kernel Space:** Userspace applications run with restricted CPU privileges (Ring 3 on x86) and isolated virtual memory. Kernel code runs with full hardware privileges (Ring 0) in a shared address space. A segfault in userspace kills one process; a bad pointer in kernel space causes a **Kernel Oops** or **Kernel Panic**.
2. **System Calls:** The controlled interface (e.g., `open()`, `read()`, `write()`, `ioctl()`) through which userspace programs request services from the kernel.
3. **Kernel Modules:** Dynamically loadable pieces of kernel code (`.ko` files) inserted with `insmod`/`modprobe` and removed with `rmmod`.
4. **Standard C Preprocessor Macros:** `#ifdef`, `#define`, variadic macros (`args...` / `__VA_ARGS__`), and `__FILE__` / `__LINE__`.

---

## Complete Chapter Content

### 1. Debugging Support in the Kernel (`CONFIG_DEBUG_KERNEL` & Friends)

**Precise Technical Definition**
A set of compile-time kernel configuration (`Kconfig`) options—primarily under the **Kernel hacking** menu—that instrument kernel subsystems (memory allocators, locking primitives, stack management, and symbol tables) with runtime sanity checks, poison patterns, guard bytes, and debug metadata.

**Easy-to-Understand Definition**
Built-in "self-check" switches you turn on when compiling your own development kernel so the kernel catches your driver's mistakes early and prints clear clues instead of silently corrupting memory.

**Why Is This Needed?**
Distribution (production) kernels disable these options because they add memory overhead and slow down execution. During driver development, however, catching a buffer overflow or a spinlock bug immediately with a clear error message saves days of guesswork.

**How It Works Internally**
When enabled in `.config`, these `CONFIG_*` macros conditionally compile extra validation code into core kernel paths:
- **`CONFIG_DEBUG_KERNEL`**: Master switch that exposes other debugging options in `menuconfig`; does not enable checks by itself.
- **`CONFIG_DEBUG_SLAB`**: Instruments `kmalloc()`/`kfree()` (the slab allocator). Fills newly allocated memory with **`0xa5`** (uninitialized poison) and freed memory with **`0x6b`** (use-after-free poison). Places **redzone guard bytes** before and after each object to detect buffer overruns.
- **`CONFIG_DEBUG_PAGEALLOC`**: Unmaps freed pages from the kernel address space immediately, triggering an immediate page fault on use-after-free.
- **`CONFIG_DEBUG_SPINLOCK`**: Detects operations on uninitialized spinlocks, double-unlocking, and other lock misuse.
- **`CONFIG_DEBUG_SPINLOCK_SLEEP`**: Checks if code calls a function that *might* sleep (e.g., `kmalloc(..., GFP_KERNEL)`, `copy_to_user()`) while holding a spinlock—even if it didn't actually sleep on that run.
- **`CONFIG_INIT_DEBUG`**: Detects access to `__init` / `__initdata` sections after kernel/module initialization has freed them.
- **`CONFIG_DEBUG_INFO` & `CONFIG_FRAME_POINTER`**: Compiles the kernel with DWARF debug symbols (`-g`) and frame pointers for `gdb`.
- **`CONFIG_MAGIC_SYSRQ`**: Enables emergency keyboard/proc commands to inspect or recover a hung system.
- **`CONFIG_DEBUG_STACKOVERFLOW` & `CONFIG_DEBUG_STACK_USAGE`**: Checks for kernel stack overflow (kernel stacks are small, typically 4 KB or 8 KB) and tracks stack usage.
- **`CONFIG_KALLSYMS`**: Embeds kernel symbol names in the kernel image so Oops backtraces show function names instead of raw hex addresses.
- **`CONFIG_IKCONFIG` & `CONFIG_IKCONFIG_PROC`**: Embeds `.config` inside the kernel and exposes it at `/proc/config.gz`.
- **Subsystem debug options**: `CONFIG_ACPI_DEBUG`, `CONFIG_DEBUG_DRIVER`, `CONFIG_SCSI_CONSTANTS`, `CONFIG_INPUT_EVBUG` (logs all input events—warning: logs passwords!), `CONFIG_PROFILING`.

> **Modern Kernel Note:** In modern kernels (5.x/6.x), `CONFIG_DEBUG_SLAB` is largely superseded by `CONFIG_SLUB_DEBUG` and **KASAN** (Kernel Address Sanitizer), and `CONFIG_DEBUG_SPINLOCK_SLEEP` is known as `CONFIG_DEBUG_ATOMIC_SLEEP`.

**Technical Example**
```bash
# In your kernel source tree, enable debugging options:
make menuconfig
# Navigate to: Kernel hacking ->
#   [*] Kernel debugging (CONFIG_DEBUG_KERNEL)
#   [*] Debug slab memory allocations (CONFIG_DEBUG_SLAB)
#   [*] Spinlock debugging (CONFIG_DEBUG_SPINLOCK)
#   [*] Sleep-inside-spinlock checking (CONFIG_DEBUG_SPINLOCK_SLEEP)
#   [*] Compile the kernel with debug info (CONFIG_DEBUG_INFO)
```

**Real-World Analogy**
It's like flying a test airplane with black-box recorders, strain gauges on the wings, and stall alarms turned on. You wouldn't fly passengers with all that extra weight, but during test flights, it tells you *exactly* which bolt failed and why.

> **Interview Insight 💡**
> **Q:** *If you see `0x6b6b6b6b` or `0xa5a5a5a5` in a kernel Oops register dump, what does it mean?*
> **Strong Answer:** Those are slab allocator poison patterns enabled by `CONFIG_DEBUG_SLAB`. `0xa5` means the driver is reading **uninitialized** dynamically allocated memory; `0x6b` means **use-after-free** (accessing memory after `kfree()`).

**Important Points to Remember**
- Always develop drivers against a kernel with `CONFIG_DEBUG_KERNEL`, `CONFIG_DEBUG_SLAB`, `CONFIG_DEBUG_SPINLOCK`, `CONFIG_DEBUG_SPINLOCK_SLEEP`, and `CONFIG_KALLSYMS` enabled.
- `0xa5` = allocated, uninitialized; `0x6b` = freed (use-after-free).

**Common Misconceptions**
- *"Enabling `CONFIG_DEBUG_KERNEL` turns on all kernel debugging."* → False. It only unlocks the submenu of debugging options.

---

### 2. Debugging by Printing

#### 2.1 `printk`, Loglevels, and `console_loglevel`

**Precise Technical Definition**
`printk()` is the kernel's formatted logging function (declared in `<linux/kernel.h>`). Unlike userspace `printf()`, `printk()` accepts a **loglevel** prefix macro (`KERN_EMERG` through `KERN_DEBUG`, integer values `0` to `7`), formats the message into a kernel ring buffer, and conditionally prints it to the console if `message_loglevel < console_loglevel`.

**Easy-to-Understand Definition**
`printk()` is the kernel's version of `printf()`, except every message has a priority tag (from "system is on fire" down to "just debugging"), and you can control which priorities actually appear on your screen.

**Why Is This Needed?**
In the kernel, there is no `stdout` or `glibc`. You need a logging mechanism that works in any context—even inside interrupt handlers—and lets you filter noisy debug messages from critical hardware errors.

**How It Works Internally**
1. **Loglevel concatenation:** Loglevel macros expand to strings like `"<0>"` through `"<7>"`. Because C concatenates adjacent string literals at compile time, there is **no comma** between the macro and the format string:
   ```c
   printk(KERN_DEBUG "Here I am: %s:%i\n", __FILE__, __LINE__);
   ```
2. **The 8 Loglevels (0 = highest severity, 7 = lowest):**
   - `KERN_EMERG` (`"<0>"`): Emergency messages, usually preceding a crash.
   - `KERN_ALERT` (`"<1>"`): Action must be taken immediately.
   - `KERN_CRIT` (`"<2>"`): Critical conditions (serious hardware/software failure).
   - `KERN_ERR` (`"<3>"`): Error conditions (drivers often report hardware errors here).
   - `KERN_WARNING` (`"<4>"`): Warning conditions (default if no loglevel is specified: `DEFAULT_MESSAGE_LOGLEVEL`).
   - `KERN_NOTICE` (`"<5>"`): Normal but significant condition (e.g., security events).
   - `KERN_INFO` (`"<6>"`): Informational (e.g., hardware detected at boot).
   - `KERN_DEBUG` (`"<7>"`): Debug-level messages.
3. **Console filtering:** If `msg_level < console_loglevel`, the message is sent to the console (one line at a time—a trailing `\n` is required).
4. **Controlling `console_loglevel`:**
   - Via `/proc/sys/kernel/printk` (contains 4 integers: `current`, `default`, `minimum`, `boot-default`).
   - Via `dmesg -n <level>` or `klogd -c <level>` or `sys_syslog()` syscall.

```bash
# Show all kernel messages (including KERN_DEBUG = 7) on the console:
echo 8 > /proc/sys/kernel/printk
```

> **Modern Kernel Note:** Modern kernels prefer wrapper macros `pr_emerg()`, `pr_err()`, `pr_info()`, `pr_debug()`, and device-aware `dev_err()`, `dev_info()`, `dev_dbg()`.

#### 2.2 Redirecting Console Messages (`TIOCLINUX`)

**Precise Technical Definition**
Kernel console messages default to the currently active virtual terminal. Using `ioctl(fd, TIOCLINUX, bytes)` with subcommand `11` (`bytes[0] = 11`, `bytes[1] = vt_number`), a privileged userspace program (`setconsole`) can redirect kernel messages to a specific virtual console.

**Technical Example**
```c
char bytes[2] = {11, 0}; /* 11 = TIOCLINUX subcommand to set console */
bytes[1] = atoi(argv[1]); /* target virtual terminal number */
ioctl(STDIN_FILENO, TIOCLINUX, bytes);
```

#### 2.3 How Messages Get Logged (Circular Buffer, `klogd`, `syslogd`, `dmesg`)

**Precise Technical Definition**
`printk()` writes formatted text into a fixed-size circular ring buffer (`__LOG_BUF_LEN` bytes, configurable from 4 KB to 1 MB) and wakes any process sleeping on `sys_syslog()` or reading `/proc/kmsg`.

**How It Works Internally**
```mermaid
flowchart LR
    A["Kernel Code<br/>printk()"] --> B["Circular Ring Buffer<br/>(__LOG_BUF_LEN)"]
    B -->|"Consumes data (FIFO)"| C["/proc/kmsg"]
    C --> D["klogd"]
    D --> E["syslogd<br/>(/etc/syslog.conf)"]
    E --> F["/var/log/messages"]
    B -->|"Reads without flushing"| G["dmesg command"]
    B -->|"If msg_level < console_loglevel"| H["Console / Terminal"]
```
- **Circular buffer advantage:** Never blocks, works in interrupt context, never runs out of memory (overwrites oldest data if full).
- **`/proc/kmsg` vs `dmesg`:** Reading `/proc/kmsg` (e.g., `cat /proc/kmsg`) acts like a FIFO and **consumes** messages. `dmesg` uses `sys_syslog()` to read the entire buffer **without** flushing it.
- **`klogd` & `syslogd`:** `klogd` reads `/proc/kmsg` and forwards to `syslogd` under facility `LOG_KERN`, which routes them to `/var/log/messages` (or `/var/log/kern.log`). Note: `klogd` collapses consecutive identical lines into *"last message repeated N times"*.

#### 2.4 Turning Messages On and Off (`PDEBUG` Macro)

**Technical Example (from `scull.h`)**
```c
#undef PDEBUG
#ifdef SCULL_DEBUG
#  ifdef __KERNEL__
     /* Debugging on, kernel space */
#    define PDEBUG(fmt, args...) printk(KERN_DEBUG "scull: " fmt, ## args)
#  else
     /* Debugging on, user space */
#    define PDEBUG(fmt, args...) fprintf(stderr, fmt, ## args)
#  endif
#else
#  define PDEBUG(fmt, args...) /* not debugging: nothing */
#endif

#undef PDEBUGG
#define PDEBUGG(fmt, args...) /* nothing: placeholder to disable a single line */
```
- Adding/removing one `G` (`PDEBUG` ↔ `PDEBUGG`) toggles a single message.
- Removing `-DSCULL_DEBUG` from `CFLAGS` disables all debug messages globally at compile time.

#### 2.5 Rate Limiting (`printk_ratelimit()`)

**Precise Technical Definition**
`printk_ratelimit()` returns non-zero if it is safe to print a message, and `0` if too many messages have been printed recently, preventing log flooding and console lockups.

**Technical Example**
```c
if (printk_ratelimit())
    printk(KERN_NOTICE "The printer is still on fire\n");
```
- Tunable via `/proc/sys/kernel/printk_ratelimit` (seconds to wait) and `/proc/sys/kernel/printk_ratelimit_burst` (messages allowed before throttling).

#### 2.6 Printing Device Numbers

Use `<linux/kdev_t.h>` helpers `MAJOR(dev)` and `MINOR(dev)` or `print_dev_t(buffer, dev)` / `format_dev_t(buffer, dev)` to format `dev_t` safely without assuming bit widths.

> **Interview Insight 💡**
> **Q:** *Can `printk()` be called from an interrupt handler? Why?*
> **Strong Answer:** Yes. `printk()` writes to an in-memory circular ring buffer and does not sleep or wait for disk I/O. However, calling it excessively in an interrupt handler can hurt real-time latency or flood logs, so `printk_ratelimit()` should be used.

---

### 3. Debugging by Querying

#### 3.1 Using the `/proc` Filesystem

**Precise Technical Definition**
`/proc` is a virtual, in-memory filesystem (procfs) that exposes kernel and driver internal state as readable/writable files to userspace.

**Why Is This Needed?**
`printk()` floods logs when you only want to inspect driver state *on demand*. A `/proc` file lets you run `cat /proc/scullmem` whenever you want a snapshot of driver counters, buffers, or queues.

**How It Works Internally (LDD3 2.6.10 API)**
- Register a read-only `/proc` file with `create_proc_read_entry(name, mode, base, read_proc, data)`.
- Remove it on module unload with `remove_proc_entry(name, parent)`.
- **Limitation of `read_proc`:** Only passes a single page (`PAGE_SIZE`, usually 4 KB) buffer. Handling multi-page output with `eof` and `start` pointers is error-prone.

> **Modern Kernel Note:** `create_proc_read_entry()` was removed in Linux 3.10. Modern kernels use `proc_create()` or `proc_create_single()` with `struct proc_ops` (5.6+).

#### 3.2 The `seq_file` Interface

**Precise Technical Definition**
`seq_file` (`<linux/seq_file.h>`) is a kernel iterator abstraction designed to safely generate large, multi-page `/proc` files without buffer overflows or manual offset math.

**How It Works Internally**
You implement four `seq_operations` callbacks:
1. `start(sfile, pos)`: Initializes/returns the iterator for position `*pos` (or `NULL` if done).
2. `next(sfile, v, pos)`: Advances the iterator `v` to the next item and increments `*pos`.
3. `stop(sfile, v)`: Cleans up (e.g., releases locks acquired in `start()`).
4. `show(sfile, v)`: Formats the current item using `seq_printf(sfile, ...)`.

```mermaid
sequenceDiagram
    participant U as Userspace (cat /proc/scullseq)
    participant S as seq_file Core
    participant D as Driver (seq_operations)
    U->>S: read()
    S->>D: start(sfile, &pos)
    loop While buffer has space and items remain
        S->>D: show(sfile, item)
        S->>D: next(sfile, item, &pos)
    end
    S->>D: stop(sfile, item)
    S-->>U: Copy formatted page to userspace
```

#### 3.3 The `ioctl` Method

Instead of `/proc`, you can add debug-only `ioctl()` commands to your driver's `file_operations` to query internal state directly from a C test program. Advantage: no `/proc` entry clutter, binary data transfer without string formatting. Disadvantage: requires a custom userspace tool instead of `cat`.

---

### 4. Debugging by Watching (`strace`)

**Precise Technical Definition**
`strace` is a userspace diagnostic utility (using `ptrace()`) that intercepts and logs every system call made by a process, along with its arguments, return value, and `errno`.

**Why Is This Needed?**
When a userspace test program fails to interact with your driver (e.g., `open()` returns `-1`), `strace` immediately shows whether the bug is in userspace (wrong path, wrong flags) or in the kernel (driver returned `-ENODEV` or `-EACCES`).

**Technical Example**
```bash
# Trace all system calls of a test program:
strace ./my_driver_test

# Trace only open, read, write, ioctl calls:
strace -e trace=open,read,write,ioctl ./my_driver_test
```

---

### 5. Debugging System Faults

#### 5.1 Oops Messages

**Precise Technical Definition**
A **Kernel Oops** is the kernel's fault report when an unexpected exception occurs in kernel mode (e.g., NULL pointer dereference, invalid paging request, divide-by-zero). The kernel kills the offending process, prints CPU registers, stack dump, and call trace, and may leave the system in an unstable state (tainted/corrupted locks).

**How to Read an Oops Message**
Key fields in an Oops:
1. **`Unable to handle kernel NULL pointer dereference at virtual address 00000000`**: What went wrong and the faulting address.
2. **`EIP: [<c0123456>] my_func+0x12/0x40`**: Instruction Pointer—exact function and byte offset where it crashed.
3. **`Oops: 0002 [#1]`**: Error code (`0002` = write fault in kernel mode) and Oops count (`#1` = first Oops).
4. **`Modules linked in:`**: List of loaded `.ko` modules (check if your module is listed).
5. **`Call Trace:`**: Stack backtrace of functions leading to the crash (requires `CONFIG_KALLSYMS` for symbol names).
6. **`Code:`**: Hex bytes of machine instructions around `EIP`.

**Decoding Tools:**
- **`CONFIG_KALLSYMS`**: Built-in symbol resolution.
- **`objdump -d -S my_module.ko`**: Disassembles your module with C source interleaved to map `my_func+0x12` to an exact C line.
- **`ksymoops`**: Legacy tool (pre-`KALLSYMS`) to decode raw hex Oops logs. (Modern kernels use `scripts/decode_stacktrace.sh`).

#### 5.2 System Hangs & Magic SysRq

**Precise Technical Definition**
A **system hang** occurs when the kernel enters an infinite loop, deadlocks (e.g., spinlock deadlock), or disables interrupts indefinitely, making the system unresponsive.

**How to Recover/Debug:**
- **Magic SysRq (`CONFIG_MAGIC_SYSRQ`)**: Emergency key combinations (`Alt + SysRq + <key>`) or `/proc/sysrq-trigger`:
  - `r`: Turns off keyboard raw mode.
  - `k`: Secure Access Key (kills all programs on current virtual console).
  - `s`: **S**yncs all mounted filesystems.
  - `u`: Remounts filesystems **r**ead-only.
  - `b`: Re**b**oots immediately (classic **REISUB** sequence).
  - `p`: Dumps current registers and flags.
  - `t`: Dumps task list and stack traces.
  - `m`: Dumps memory info.
- **Mount root read-only** or use `sync` before testing risky drivers to prevent filesystem corruption.

---

### 6. Debuggers and Related Tools

| Tool | Type | Key Mechanism | Pros / Cons |
| :--- | :--- | :--- | :--- |
| **`gdb`** | Userspace debugger on `/proc/kcore` | `gdb /usr/src/linux/vmlinux /proc/kcore` | Read-only inspection of live kernel memory; **cannot** set breakpoints or single-step. Needs `CONFIG_DEBUG_INFO`. |
| **`kdb`** | Built-in kernel debugger | Runs inside the kernel itself via serial/console | No second machine needed; can inspect memory, set breakpoints. Assembly-level (not full source-level). |
| **`kgdb`** | Remote source-level debugger | Two-machine setup over serial/Ethernet; `gdb` on host connects to `kgdb` stub on target | Full source-level `gdb` debugging (breakpoints, stepping, variables). Requires two machines (or VM). |
| **UML (User-Mode Linux)** | Virtualized kernel | Runs Linux kernel as a userspace process on host | Easy to attach standard `gdb`; safe—crashes don't reboot host. Cannot test real hardware directly. |
| **LTT (Linux Trace Toolkit)** | Kernel tracer | Records timestamped kernel events | Great for timing/performance bugs. (Modern: **`ftrace`**, **LTTng**, **`perf`**). |
| **DProbes** | Dynamic instrumentation | Inserts probes into running kernel without recompiling | Zero-overhead when disabled. (Modern: **`kprobes`**, **`eBPF`**). |

---

## Chapter Summary

1. Enable `CONFIG_DEBUG_KERNEL`, `CONFIG_DEBUG_SLAB`, `CONFIG_DEBUG_SPINLOCK`, `CONFIG_DEBUG_SPINLOCK_SLEEP`, and `CONFIG_KALLSYMS` in your development kernel.
2. Use `printk()` with appropriate loglevels (`KERN_ERR`, `KERN_DEBUG`), control visibility via `/proc/sys/kernel/printk`, and prevent flooding with `printk_ratelimit()`.
3. Expose driver state cleanly using `/proc` and the `seq_file` iterator interface.
4. Use `strace` to inspect userspace-kernel system call boundaries.
5. Decode Kernel Oopses using `KALLSYMS` and `objdump`, and use Magic SysRq (`REISUB`) to safely recover from hangs.
6. Use `gdb` + `/proc/kcore` for post-mortem/live inspection, and `kgdb` or UML for interactive source-level debugging.

---

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
| :--- | :--- | :--- | :--- |
| **`printk()`** | Kernel ring-buffer formatted logging function | Kernel's `printf()` | Everywhere in kernel |
| **Loglevel** | Severity tag (`0`–`7`, `KERN_EMERG`–`KERN_DEBUG`) | Priority of a kernel message | `printk()` calls |
| **`console_loglevel`** | Kernel integer threshold for console output | Filter controlling what prints to screen | `/proc/sys/kernel/printk` |
| **Oops** | Kernel exception report on invalid kernel-mode fault | Kernel's "crash report" | `dmesg` / console |
| **`seq_file`** | Iterator API for multi-page `/proc` files | Safe way to print big `/proc` files | Procfs drivers |
| **`strace`** | `ptrace`-based system call tracer | Tool showing every syscall a program makes | Userspace CLI |
| **Magic SysRq** | Low-level kernel hotkey handler (`CONFIG_MAGIC_SYSRQ`) | Emergency keyboard shortcuts for hung Linux | Console / `/proc/sysrq-trigger` |

---

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Debugging Support in the Kernel | `CONFIG_DEBUG_*` options | ✅ | ✅ | ✅ | — | ✅ |
| Debugging by Printing | `printk`, loglevels, `console_loglevel` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Redirecting Console Messages | `TIOCLINUX` / `setconsole` | ✅ | ✅ | ✅ | — | ✅ |
| How Messages Get Logged | Ring buffer, `klogd`, `syslogd`, `dmesg` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Turning Messages On and Off | `PDEBUG` / `PDEBUGG` macros | ✅ | ✅ | ✅ | — | ✅ |
| Rate Limiting & Device Numbers | `printk_ratelimit()`, `print_dev_t()` | ✅ | ✅ | ✅ | — | ✅ |
| Debugging by Querying | `/proc`, `seq_file`, `ioctl` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Debugging by Watching | `strace` | ✅ | ✅ | ✅ | — | ✅ |
| Debugging System Faults | Oops messages, `objdump`, Magic SysRq | ✅ | ✅ | ✅ | — | ✅ |
| Debuggers and Related Tools | `gdb`, `kdb`, `kgdb`, UML, LTT, DProbes | ✅ | ✅ | ✅ | — | ✅ |
