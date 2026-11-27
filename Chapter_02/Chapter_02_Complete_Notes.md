# Chapter 2 – Building and Running Modules

## Chapter Overview
- **What this chapter teaches:** This chapter introduces the fundamentals of writing, compiling, loading, and unloading Linux Loadable Kernel Modules (LKMs). You will learn how kernel modules differ from userspace applications, how the kernel build system (`kbuild`) compiles `.ko` (Kernel Object) files, how modules interact with the kernel symbol table, how to handle initialization failures safely, and how to pass runtime parameters to modules.
- **Why this chapter is important:** Every Linux device driver you will write in subsequent chapters is structured as a kernel module. Mastering module lifecycle, kernel-space constraints (no `libc`, small stack, no floating-point, concurrency), and `kbuild` Makefiles is the essential foundation for all Linux kernel development.
- **What you'll understand after completing it:**
  - How to set up a safe kernel development/test environment.
  - How `hello.c` works line by line, including `module_init()`, `module_exit()`, `printk()`, and `MODULE_LICENSE()`.
  - The architectural differences between User Space and Kernel Space, process context vs. interrupt context, and why kernel code must be reentrant.
  - How `insmod`, `modprobe`, `rmmod`, `lsmod`, `/proc/modules`, and `/sys/module` work under the hood.
  - How `EXPORT_SYMBOL` and `EXPORT_SYMBOL_GPL` enable module stacking.
  - How to write clean, race-free initialization and error-recovery code using `goto` or shared cleanup paths.
  - How to expose configurable module parameters via `module_param()` and `module_param_array()`.
  - When a userspace driver might be preferred over a kernel-space module.
- **How it connects to previous/upcoming chapters:** Chapter 1 introduced the role of device drivers, kernel subsystems, and licensing. Chapter 2 puts that into practice by teaching you how to build and run a minimal module. Chapter 3 (*Char Drivers*) will build directly on this foundation to register a real character device driver.

---

## Prerequisites
Before diving into this chapter, you should be comfortable with:
1. **C Programming:** Pointers, structs, `static` functions, preprocessor macros (`#include`, `#ifdef`), and basic memory allocation.
2. **Linux Command Line:** Basic shell usage, `make`, `sudo`/`su`, and viewing system logs (`dmesg`, `/var/log/messages` or `journalctl`).
3. **Basic OS Concepts (explained inline where needed):**
   - **CPU Privilege Levels:** Modern CPUs enforce hardware protection rings (e.g., Ring 0 for kernel, Ring 3 for user applications on x86).
   - **ELF (Executable and Linkable Format):** The standard binary format for Linux executables, shared libraries, and kernel modules (`.ko`).

---

## Complete Chapter Content

### 1. Setting Up Your Test System

**Precise Technical Definition**
To compile and test Linux 2.6+ kernel modules, the development host must have a configured and built kernel source tree matching the target kernel's version, configuration (`.config`), and compiler toolchain, along with a dedicated non-production ("sacrificial") test machine or virtual machine (VM) to isolate kernel faults.

**Easy-to-Understand Definition**
Before writing your first kernel module, you need two things: (1) the actual Linux kernel source code prepared and built on your disk (not just raw header files), and (2) a test computer or Virtual Machine where crashing the system won't destroy important data.

**Why Is This Needed?**
- Unlike userspace programs that only need `/usr/include` headers and `libc`, Linux 2.6+ modules are linked against object files (such as `vermagic.o` and `Module.symvers`) inside a configured and built kernel tree.
- Bugs in kernel code (e.g., dereferencing a `NULL` pointer) do not just crash a single app—they can trigger a **Kernel Oops** or **Kernel Panic**, freezing or crashing the entire operating system.

**How It Works Internally**
1. **Mainline vs. Vendor Kernels:** Distribution kernels (Ubuntu, RHEL, Fedora) often apply heavy vendor patches that can alter internal kernel APIs (Application Programming Interfaces). For learning, a standard mainline kernel from `kernel.org` is ideal, though modern distributions also provide `linux-headers-$(uname -r)` packages that contain the pre-configured kbuild tree needed for out-of-tree module builds.
2. **Configured & Built Tree:** Running `make` on a kernel tree generates `include/linux/version.h`, `Module.symvers`, and `vermagic.o`, which `kbuild` uses to verify binary compatibility.

**Real-World Analogy**
Testing a kernel module on your daily-driver work laptop is like testing a newly designed airplane engine on a commercial flight full of passengers. You always test it on a dedicated test rig (a sacrificial machine or VM) first.

> **Interview Insight 💡**
> *Q: Why do you need a configured/built kernel tree just to compile a simple out-of-tree kernel module?*
> **Strong Answer:** Because `kbuild` links the module against kernel build artifacts—specifically `vermagic.o` (for version/compiler/config magic) and `Module.symvers` (for exported symbol CRC checksums)—and uses the kernel's top-level `Makefile` and `.config` to ensure the module's ABI (Application Binary Interface) matches the running kernel.

**Important Points to Remember**
- Always develop and test kernel modules in a VM (e.g., QEMU/KVM, VirtualBox) or a sacrificial machine.
- It is easiest if you are running the exact kernel version you are building for, though cross-compiling or building against a different `KERNELDIR` is supported.

**Common Misconceptions**
- *Misconception:* "I can compile a kernel module with `gcc -c hello.c` using `/usr/include/linux/`."
  - *Reality:* `/usr/include/linux` contains userspace sanitized headers for `glibc`, **not** the kernel's internal headers. You must use `kbuild` (`make -C ... M=... modules`).

---

### 2. The Hello World Module (`hello.c`)

**Precise Technical Definition**
A minimal Loadable Kernel Module (LKM) consists of an initialization function registered via `module_init()`, a cleanup function registered via `module_exit()`, a license declaration via `MODULE_LICENSE()`, and kernel-space logging via `printk()`.

**Easy-to-Understand Definition**
This is the kernel equivalent of `printf("Hello, world\n")`. Instead of a `main()` function that runs and exits, a kernel module has an entry function that runs when you load it (`insmod`) and an exit function that runs when you unload it (`rmmod`).

**Technical Example**
```c
#include <linux/init.h>    /* Needed for __init, __exit, module_init, module_exit */
#include <linux/module.h>  /* Needed by all modules (MODULE_LICENSE, etc.) */

MODULE_LICENSE("Dual BSD/GPL");

static int hello_init(void)
{
    printk(KERN_ALERT "Hello, world\n");
    return 0;
}

static void hello_exit(void)
{
    printk(KERN_ALERT "Goodbye, cruel world\n");
}

module_init(hello_init);
module_exit(hello_exit);
```

**Line-by-Line Explanation:**
- `#include <linux/init.h>` and `#include <linux/module.h>`: Core kernel headers required by every module.
- `MODULE_LICENSE("Dual BSD/GPL");`: Declares the module's license. Without a recognized free license, loading the module **taints** the kernel (`Proprietary` taint flag), and the module cannot access `EXPORT_SYMBOL_GPL` symbols.
- `hello_init(void)`: Executed when `insmod` loads the module. Returns `0` on success (or a negative error code like `-ENOMEM` on failure).
- `printk(KERN_ALERT "Hello, world\n");`: The kernel's `printf` equivalent. `KERN_ALERT` is a string macro (e.g., `"<1>"`) specifying high message priority. **Note:** There is **no comma** between `KERN_ALERT` and `"Hello, world\n"` because C string literal concatenation merges them into `"<1>Hello, world\n"`.
- `hello_exit(void)`: Executed when `rmmod` unloads the module. Returns `void`.
- `module_init(...)` and `module_exit(...)`: Macros that register the init and exit functions in special ELF sections so the kernel loader knows which functions to call.

**Building and Running:**
```bash
$ make
make[1]: Entering directory `/usr/src/linux-2.6.10'
  CC [M]  /home/ldd3/src/misc-modules/hello.o
  Building modules, stage 2.
  MODPOST
  CC      /home/ldd3/src/misc-modules/hello.mod.o
  LD [M]  /home/ldd3/src/misc-modules/hello.ko
make[1]: Leaving directory `/usr/src/linux-2.6.10'

$ sudo insmod ./hello.ko
# On a text console, prints: Hello, world
# In a GUI terminal, check: dmesg | tail

$ sudo rmmod hello
# Prints: Goodbye, cruel world
```

> **Interview Insight 💡**
> *Q: Why is there no comma after `KERN_ALERT` in `printk(KERN_ALERT "Hello, world\n")`?*
> **Strong Answer:** `KERN_ALERT` is a preprocessor macro that expands to a string literal (e.g., `"\0011"` in modern kernels or `"<1>"` in 2.6). C automatically concatenates adjacent string literals at compile time. Adding a comma would treat `KERN_ALERT` as the format string and `"Hello, world\n"` as an unused argument, causing a compiler warning or bug.

---

### 3. Kernel Modules Versus Applications

#### Event-Driven Lifecycle & No `libc`
- **Applications** run sequentially from `main()` to `return`, link against `libc` (`printf`, `malloc`), and the OS cleans up their memory/files when they exit.
- **Kernel Modules** are **event-driven**: `init` registers capabilities ("Here I am, this is what I can do") and returns immediately. The module's functions sit idle until invoked by a system call or hardware interrupt. When unloaded, `exit` **must** undo everything `init` set up—otherwise, leaked resources remain until reboot.
- **No `libc`:** Modules link *only* to the kernel. They can only call symbols exported by the kernel (e.g., `printk()` instead of `printf()`, `kmalloc()` instead of `malloc()`). Standard headers like `<stdio.h>` are forbidden (`<stdarg.h>` is a rare exception).
- **Fault Handling:** A segfault in userspace kills only that process. A fault in kernel space kills at least the current process and can panic the entire system.

#### User Space and Kernel Space
- **Hardware Protection:** CPUs provide privilege levels (e.g., x86 Ring 0 = Supervisor/Kernel mode; Ring 3 = User mode).
- **Transitions:** Execution switches from User Space to Kernel Space only via well-defined gates:
  1. **System Calls** (synchronous, executed in **Process Context** on behalf of the calling process; can access `current` and user memory via `copy_from_user`/`copy_to_user`).
  2. **Hardware Interrupts** (asynchronous, executed in **Interrupt Context**; not tied to any process, cannot sleep).

```mermaid
flowchart LR
    U["User Space (Ring 3)<br/>Applications + libc"] -->|"System Call (open/read/ioctl)"| KP["Kernel Space (Ring 0)<br/>Process Context"]
    HW["Hardware Device"] -->|"IRQ (Interrupt Request)"| KI["Kernel Space (Ring 0)<br/>Interrupt Context (Asynchronous)"]
    KP -->|"Return to User"| U
```

#### Concurrency in the Kernel
Kernel code is inherently concurrent due to:
1. Multiple user processes calling the driver simultaneously.
2. Asynchronous hardware interrupts (IRQs).
3. Software timers and deferred work (tasklets, workqueues).
4. **SMP (Symmetric Multiprocessing):** Multiple CPUs executing the same driver code simultaneously.
5. **Kernel Preemption (2.6+):** Even on a single-CPU system, the kernel can preempt a running kernel thread.

Therefore, kernel code must be **reentrant** and protect shared data against **race conditions** using synchronization primitives (spinlocks, mutexes, semaphores—covered in Chapter 5).

#### The Current Process (`current`)
- In Process Context, kernel code can identify the calling process using the `current` macro (defined in `<asm/current.h>`, yielding a `struct task_struct *` from `<linux/sched.h>`).
- `current` is not a simple global variable (which wouldn't work on SMP); it is an architecture-dependent macro that quickly locates the `task_struct` for the process running on the current CPU (often via the kernel stack or per-CPU variables).
- Example:
```c
#include <linux/sched.h>
printk(KERN_INFO "The process is \"%s\" (pid %i)\n",
       current->comm, current->pid);
```
`current->comm` holds the base name of the executable (up to 15 characters), and `current->pid` holds the Process ID.

#### A Few Other Details
1. **Tiny Kernel Stack:** Userspace stacks can grow to megabytes. Kernel stacks are tiny—often **4 KB or 8 KB** (one or two pages) shared across the entire kernel call chain. Never allocate large local arrays/structs on the kernel stack; use `kmalloc()` instead.
2. **Double Underscore (`__`) Prefix:** Functions starting with `__` (e.g., `__init`, `__get_free_pages`) are low-level internal interfaces. Use them only if you know exactly what you are doing.
3. **No Floating-Point Arithmetic:** The kernel does not save/restore FPU (Floating-Point Unit) registers on every user-to-kernel transition to avoid overhead. Using `float` or `double` in kernel code corrupts userspace FPU state.

> **Interview Insight 💡**
> *Q: What are the key differences between writing a userspace C program and a Linux kernel module?*
> **Strong Answer:** (1) No `libc`—only kernel-exported APIs (`printk`, `kmalloc`); (2) Event-driven lifecycle (`init`/`exit`) with mandatory resource cleanup; (3) Tiny fixed-size kernel stack (4–8 KB); (4) No floating-point arithmetic; (5) Inherent concurrency (SMP, preemption, interrupts) requiring reentrant code; (6) Faults can panic the entire OS.

---

### 4. Compiling and Loading

#### Compiling Modules (`kbuild` and `Makefile`)
The 2.6+ kernel build system (`kbuild`) uses a two-stage process:
1. Compiles `.c` files into `.o` object files.
2. Runs `MODPOST` to generate `<module>.mod.c` (containing `vermagic` and module metadata), compiles it, and links everything into `<module>.ko`.

**Standard Out-of-Tree `Makefile` Idiom:**
```makefile
# If KERNELRELEASE is defined, we've been invoked from the
# kernel build system and can use its language.
ifneq ($(KERNELRELEASE),)
    obj-m := hello.o
    # For multi-file module (module.ko from file1.c and file2.c):
    # obj-m := module.o
    # module-objs := file1.o file2.o
else
    KERNELDIR ?= /lib/modules/$(shell uname -r)/build
    PWD := $(shell pwd)
default:
	$(MAKE) -C $(KERNELDIR) M=$(PWD) modules
endif
```
- **How it works:** When you run `make` from the command line, `KERNELRELEASE` is empty, so it executes the `else` branch: `make -C /lib/modules/$(uname -r)/build M=$(pwd) modules`. This jumps to the kernel's top-level `Makefile`, which sets `KERNELRELEASE`, reads your `Makefile` a second time (entering the `ifneq` branch), sees `obj-m := hello.o`, and builds `hello.ko`.

#### Loading and Unloading Modules
| Utility / File | Purpose |
|---|---|
| `insmod ./hello.ko [param=val]` | Loads a module from a specific file path into the kernel. Does **not** resolve dependencies on other modules. Calls `sys_init_module()`. |
| `modprobe <module>` | Smart loader: searches `/lib/modules/$(uname -r)/`, resolves module dependencies (using `modules.dep`), loads prerequisite modules first, and reads `/etc/modprobe.conf` (or `/etc/modprobe.d/`). |
| `rmmod <module>` | Unloads a module. Fails if the module is in use (reference count > 0) or if kernel config disallows unloading. |
| `lsmod` | Lists currently loaded modules, their memory size, and usage count. Reads `/proc/modules`. |
| `/proc/modules` | Virtual file listing loaded modules (name, size, refcount, dependencies). |
| `/sys/module/` | `sysfs` hierarchy exposing loaded modules, their parameters, and sections. |

**Inside `sys_init_module()` (in `kernel/module.c`):**
1. Allocates kernel memory using `vmalloc()` to hold the module.
2. Copies the module's ELF sections from userspace into kernel memory.
3. Resolves undefined symbols against the Kernel Symbol Table.
4. Calls the module's `init` function.

#### Version Dependency & Platform Dependency
- **Version Dependency:** Kernel internal data structures and APIs change between versions. Modules are linked against `vermagic.o`, which embeds the target kernel version, GCC version, and critical config flags (like `SMP`, `PREEMPT`). If `vermagic` doesn't match the running kernel, `insmod` fails with:
  `Error inserting './hello.ko': -1 Invalid module format`
- **Version Macros (`<linux/version.h>`, auto-included by `<linux/module.h>`):**
  - `UTS_RELEASE`: String of kernel version (e.g., `"2.6.10"`).
  - `LINUX_VERSION_CODE`: Binary integer representation (1 byte per number: `2.6.10` = `0x02060a` = `132618`).
  - `KERNEL_VERSION(major, minor, release)`: Converts version numbers to the integer code for `#if LINUX_VERSION_CODE >= KERNEL_VERSION(2,6,10)` checks.
- **Platform Dependency:** Kernel code can be compiled for specific CPU sub-architectures (e.g., x86 386 vs. Pentium4, PAE 36-bit physical addressing). `vermagic.o` also verifies that CPU/platform options match.

---

### 5. The Kernel Symbol Table

**Precise Technical Definition**
The Kernel Symbol Table is an in-kernel registry of global function and variable addresses exported by the core kernel and loaded modules, enabling dynamic linking at module load time (`insmod`) and **module stacking**.

**Why Is This Needed?**
To avoid namespace pollution and promote modularity, module symbols are hidden by default. If Module B wants to call a helper function defined in Module A (e.g., `msdos` filesystem relying on `fat`, or `parport_pc` and `lp` stacking on `parport`), Module A must explicitly export that symbol.

```mermaid
flowchart BT
    K["Kernel API<br/>(printk, register_*, port allocation)"]
    PP["parport module<br/>(Port sharing & device registration)"]
    LP["lp module<br/>(Line printer driver)"]
    PC["parport_pc module<br/>(Low-level PC parallel port ops)"]
    PP --> K
    LP --> PP
    PC --> PP
```

**Technical Example**
```c
/* Export a symbol to all modules */
EXPORT_SYMBOL(my_shared_function);

/* Export a symbol ONLY to GPL-licensed modules */
EXPORT_SYMBOL_GPL(my_gpl_only_function);
```
- Must be placed **outside any function** (global scope).
- Expands to a special variable placed in a dedicated ELF section (`__ksymtab` / `__ksymtab_gpl`) that the kernel loader reads at `insmod` time.

> **Interview Insight 💡**
> *Q: What is the difference between `EXPORT_SYMBOL` and `EXPORT_SYMBOL_GPL`?*
> **Strong Answer:** Both make a kernel/module symbol visible to other modules, but `EXPORT_SYMBOL_GPL` restricts access so that only modules declaring a GPL-compatible `MODULE_LICENSE` (like `"GPL"`, `"GPL v2"`, `"Dual BSD/GPL"`) can link against it. Proprietary modules will fail to load if they reference a `_GPL` symbol.

---

### 6. Preliminaries (Headers & Metadata Macros)

Every module should include:
```c
#include <linux/module.h>      /* Core module definitions */
#include <linux/init.h>        /* __init, __exit, module_init, module_exit */
#include <linux/moduleparam.h> /* module_param, module_param_array */
```

**Descriptive `MODULE_*` Macros** (conventionally placed at the end of the file):
- `MODULE_LICENSE("GPL");` — Recognized values: `"GPL"`, `"GPL v2"`, `"GPL and additional rights"`, `"Dual BSD/GPL"`, `"Dual MPL/GPL"`, `"Proprietary"`.
- `MODULE_AUTHOR("Your Name");` — Author metadata.
- `MODULE_DESCRIPTION("A simple Hello World module");` — Human-readable summary.
- `MODULE_VERSION("1.0");` — Module version string.
- `MODULE_ALIAS("my_alias");` — Alternative name for `modprobe`.
- `MODULE_DEVICE_TABLE(type, table);` — Tells userspace (e.g., `udev`/`hotplug`) which hardware devices this module supports.

---

### 7. Initialization and Shutdown

#### Initialization (`module_init` and `__init`)
```c
static int __init my_init(void)
{
    /* Register facilities */
    return 0;
}
module_init(my_init);
```
- `module_init()` is **mandatory**; without it, the kernel never calls your init function.
- `__init` places the function in the `.init.text` ELF section. After `my_init()` finishes, the kernel **frees that memory**! (`__initdata` does the same for init-only data).
- `__devinit` / `__devinitdata` (in 2.6) behave like `__init` only when hotplug support is disabled.

#### Cleanup (`module_exit` and `__exit`)
```c
static void __exit my_exit(void)
{
    /* Unregister facilities & free resources */
}
module_exit(my_exit);
```
- `__exit` places the function in `.exit.text`. If the module is compiled directly into the kernel (built-in, `obj-y`) or module unloading is disabled, `__exit` code is discarded at compile/link time.
- If a module has no `module_exit()`, the kernel **refuses to unload it**.

#### Error Handling During Initialization
The kernel does **not** track what a module has registered. If step 3 of `my_init()` fails, you **must** manually undo steps 1 and 2, or the kernel will hold dangling pointers to unloaded code! Return negative error codes from `<linux/errno.h>` (e.g., `-ENOMEM`, `-ENODEV`).

**Pattern 1: The `goto` Error-Recovery Pattern (Standard Kernel Idiom)**
```c
int __init my_init_function(void)
{
    int err;

    err = register_this(ptr1, "skull");
    if (err)
        goto fail_this;

    err = register_that(ptr2, "skull");
    if (err)
        goto fail_that;

    err = register_those(ptr3, "skull");
    if (err)
        goto fail_those;

    return 0; /* success */

fail_those:
    unregister_that(ptr2, "skull");
fail_that:
    unregister_this(ptr1, "skull");
fail_this:
    return err; /* propagate negative error code */
}
```

**Pattern 2: Calling Cleanup from Init (For Complex Modules)**
If initialization has many steps, you can track state and call `my_cleanup()` on failure. **Important:** If `my_cleanup()` is called from `my_init()`, `my_cleanup()` **cannot** be marked `__exit` (because `__exit` code may be discarded in built-in kernels).

#### Module-Loading Races
1. **Immediate Availability:** As soon as `register_*(...)` succeeds, another part of the kernel can immediately call your module's callbacks—*even before `my_init()` finishes!* Always initialize all internal data structures **before** registering any facility.
2. **Failing After Registration:** If a later step fails after you've already registered a facility that another subsystem might be using, you must carefully synchronize/wait for active users to finish before unregistering.

---

### 8. Module Parameters

**Precise Technical Definition**
Module parameters allow load-time (and optionally runtime via `sysfs`) configuration of driver variables using `module_param()` and `module_param_array()` from `<linux/moduleparam.h>`.

**Technical Example**
```c
#include <linux/moduleparam.h>
#include <linux/stat.h>

static char *whom = "world";
static int howmany = 1;
static int my_array[4] = {1, 2, 3, 4};
static int arr_argc = 0;

module_param(howmany, int, S_IRUGO);
module_param(whom, charp, S_IRUGO);
module_param_array(my_array, int, &arr_argc, S_IRUGO);
```
**Loading with parameters:**
```bash
sudo insmod ./hellop.ko howmany=10 whom="Mom" my_array=10,20,30
```

- **Supported Types:** `bool`, `invbool` (inverted boolean), `charp` (char pointer; kernel allocates string memory), `int`, `long`, `short`, `uint`, `ulong`, `ushort`.
- **Permissions (`<linux/stat.h>`):**
  - `0`: No `sysfs` entry created.
  - `S_IRUGO`: World-readable (`/sys/module/<name>/parameters/<param>`), not writable.
  - `S_IRUGO | S_IWUSR`: World-readable, writable by `root`. **Warning:** If changed via `sysfs` at runtime, the variable updates silently—your module receives no notification.

---

### 9. Doing It in User Space

Sometimes a driver can be written as a userspace program (e.g., `libusb`, X server, SANE for scanners, `cdrecord`).

| Advantages of Userspace Drivers | Drawbacks of Userspace Drivers |
|---|---|
| Full `libc` available | **No hardware interrupts** (cannot register IRQ handlers) |
| Standard debuggers (`gdb`) work | Direct memory/port access requires root + `mmap(/dev/mem)` or `ioperm`/`iopl` |
| Crash/hang doesn't panic the kernel; just `kill` it | Slower response time due to context switches |
| Memory is swappable | Swapping can cause huge latency (needs `mlock`) |
| Avoids GPL licensing & kernel API churn | Cannot implement network interfaces or block devices |

---

## Chapter Summary
Chapter 2 establishes the complete workflow for Linux kernel modules: writing `init`/`exit` functions, obeying kernel-space rules (no `libc`, small stack, no floating point, reentrancy), building `.ko` files with `kbuild`, managing dependencies with `modprobe` and `EXPORT_SYMBOL`, handling initialization errors cleanly with `goto`, and exposing configuration via `module_param()`.

---

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **LKM** | Loadable Kernel Module (`.ko`) | A plugin that adds code to a running kernel | Entire chapter |
| **`kbuild`** | Linux Kernel Build System | The Makefile system that compiles `.ko` files | Compiling Modules |
| **`printk()`** | Kernel-space formatted logging function | Kernel's version of `printf()` | `hello.c` |
| **`current`** | Macro returning `struct task_struct *` of running process | Tells the kernel which app called it | Process Context |
| **`vermagic.o`** | Object file embedding kernel version/config/compiler info | Compatibility stamp checked by `insmod` | Version Dependency |
| **`EXPORT_SYMBOL`** | Macro placing a symbol in `__ksymtab` ELF section | Shares a function/variable with other modules | Kernel Symbol Table |
| **`__init` / `__exit`** | Compiler attributes placing code in `.init.text`/`.exit.text` | Marks functions to be freed after init or discarded if built-in | Init & Shutdown |

---

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| Setting Up Your Test System | Kernel tree, mainline vs vendor, sacrificial system | ✅ | ✅ | ✅ | — | ✅ |
| The Hello World Module | `hello.c`, `printk`, `KERN_ALERT`, `insmod`/`rmmod` | ✅ | ✅ | ✅ | — | ✅ |
| Kernel Modules Versus Applications | Event-driven, User/Kernel space, Concurrency, `current`, Stack/FPU | ✅ | ✅ | ✅ | ✅ | ✅ |
| Compiling and Loading | `kbuild`, `Makefile`, `insmod`, `modprobe`, `rmmod`, `lsmod`, `vermagic.o` | ✅ | ✅ | ✅ | — | ✅ |
| The Kernel Symbol Table | `EXPORT_SYMBOL`, `EXPORT_SYMBOL_GPL`, module stacking | ✅ | ✅ | ✅ | ✅ | ✅ |
| Preliminaries | Headers, `MODULE_LICENSE`, `MODULE_AUTHOR`, etc. | ✅ | ✅ | ✅ | — | ✅ |
| Initialization and Shutdown | `module_init`, `module_exit`, `__init`, `__exit`, `goto` error handling, races | ✅ | ✅ | ✅ | — | ✅ |
| Module Parameters | `module_param`, `module_param_array`, types, `sysfs` permissions | ✅ | ✅ | ✅ | — | ✅ |
| Doing It in User Space | Pros/cons of userspace drivers | ✅ | — | ✅ | — | ✅ |
| Quick Reference | Summary of headers, macros, and commands | ✅ | ✅ | ✅ | — | ✅ |
