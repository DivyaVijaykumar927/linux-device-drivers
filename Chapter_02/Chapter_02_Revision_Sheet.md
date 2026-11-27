# Chapter 2 Quick Revision Sheet — Building and Running Modules

## Key Definitions (one-liners)
- **LKM (Loadable Kernel Module):** A `.ko` object file dynamically linked into the running kernel at runtime.
- **`kbuild`:** The Linux kernel's two-stage Makefile build system used to compile `.ko` modules.
- **`printk()`:** The kernel's `printf()` equivalent (supports log levels like `KERN_ALERT`; no floating-point).
- **`current`:** Macro returning `struct task_struct *` of the process currently executing on the CPU.
- **`vermagic.o`:** Kernel object file embedding version, GCC, and config flags to verify module compatibility.

## Important APIs & Macros
| API / Macro | Header | Purpose |
|---|---|---|
| `module_init(fn)` | `<linux/init.h>` | Registers module initialization function |
| `module_exit(fn)` | `<linux/init.h>` | Registers module cleanup function |
| `__init` / `__exit` | `<linux/init.h>` | Places code in `.init.text` (freed after init) / `.exit.text` |
| `MODULE_LICENSE(str)` | `<linux/module.h>` | Declares license (`"GPL"`, `"Dual BSD/GPL"`, etc.) |
| `EXPORT_SYMBOL(sym)` | `<linux/module.h>` | Exports symbol to all modules |
| `EXPORT_SYMBOL_GPL(sym)` | `<linux/module.h>` | Exports symbol only to GPL-compatible modules |
| `module_param(var, type, perm)` | `<linux/moduleparam.h>` | Exposes load-time/sysfs parameter |
| `module_param_array(arr, type, &num, perm)` | `<linux/moduleparam.h>` | Exposes comma-separated array parameter |
| `KERNEL_VERSION(a, b, c)` | `<linux/version.h>` | Converts version numbers to `LINUX_VERSION_CODE` integer |

## Important Data Structures & Variables
- **`struct task_struct *current`:** (`<linux/sched.h>`) Represents the current process (`current->pid`, `current->comm`).
- **`obj-m`:** `kbuild` Makefile variable specifying which `.o` files should be built into `.ko` modules.

## Important Commands & Files
- `insmod ./mod.ko [param=val]` — Load module from path (no dependency resolution).
- `modprobe mod` — Load module + resolve dependencies from `/lib/modules/$(uname -r)/`.
- `rmmod mod` — Unload module (fails if refcount > 0).
- `lsmod` — List loaded modules (reads `/proc/modules`).
- `/sys/module/<name>/parameters/` — `sysfs` directory exposing module parameters.

## Important Workflows
1. **Out-of-Tree Build:** `make` → `KERNELRELEASE` empty → `make -C $(KERNELDIR) M=$(PWD) modules` → `KERNELRELEASE` set → `obj-m` → `MODPOST` → `.ko`.
2. **Error Recovery in `init`:** Register A → Register B (fails) → `goto fail_b` → Unregister A → `return -ERRNO`.

## Critical Concepts
- **No `libc`**, **no floating-point**, **tiny 4–8 KB kernel stack**, **inherent concurrency** (SMP, preemption, IRQs).
- Initialize all internal data **before** calling `register_*()` to avoid module-loading race conditions.

## Chapter at a Glance
```mermaid
flowchart TD
    S["Source: hello.c + Makefile"] -->|"kbuild (make)"| KO["hello.ko (with vermagic)"]
    KO -->|"insmod / modprobe"| K["Kernel Space (sys_init_module)"]
    K -->|"calls"| INIT["hello_init() (__init)"]
    INIT -->|"registers"| SYM["Kernel Symbol Table (EXPORT_SYMBOL)"]
    K -->|"rmmod"| EXIT["hello_exit() (__exit)"]
```
