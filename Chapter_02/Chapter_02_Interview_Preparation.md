# Chapter 2 Interview Preparation — Building and Running Modules

## Beginner Questions (with detailed answers)

1. **What is a Loadable Kernel Module (LKM), and why do we use it instead of compiling everything into the kernel?**
   - **Answer:** An LKM (`.ko` file) is an object file containing code that extends the running Linux kernel dynamically without requiring a reboot. We use LKMs to keep the base kernel image small, load drivers only for hardware actually present, and speed up driver development (edit-compile-`rmmod`-`insmod` without rebooting).

2. **What is the difference between `printk()` and `printf()`?**
   - **Answer:** `printf()` is a userspace `libc` function that writes to `stdout` and supports floating-point formatting (`%f`). `printk()` is a kernel-space function exported by the kernel itself; it writes to the kernel log ring buffer (viewed via `dmesg` or `/var/log/messages`), supports log-level prefixes (like `KERN_ALERT`, `KERN_INFO`), and does **not** support floating-point numbers.

3. **What happens if you omit `MODULE_LICENSE()` in a kernel module?**
   - **Answer:** The kernel assumes the module is `"Proprietary"` and marks the kernel as **tainted** (`P` flag in `/proc/sys/kernel/tainted`). Additionally, the module will be blocked from calling any kernel symbols exported with `EXPORT_SYMBOL_GPL()`.

4. **What is the difference between `insmod` and `modprobe`?**
   - **Answer:** `insmod` loads a single `.ko` file from a given path and fails if any symbols it needs are unresolved. `modprobe` is dependency-aware: it searches `/lib/modules/$(uname -r)/`, reads `modules.dep`, automatically loads any prerequisite modules first, and applies configuration options from `/etc/modprobe.conf` (or `/etc/modprobe.d/`).

---

## Intermediate Questions (with detailed answers)

5. **Explain how the two-stage `kbuild` Makefile works for out-of-tree modules.**
   - **Answer:** When you run `make`, `KERNELRELEASE` is undefined, so the `Makefile` invokes `make -C /lib/modules/$(uname -r)/build M=$(pwd) modules`. This enters the kernel's top-level `Makefile`, which sets `KERNELRELEASE` and re-reads your `Makefile`. On the second pass, `ifneq ($(KERNELRELEASE),)` is true, `obj-m := hello.o` is evaluated, and `kbuild` compiles `hello.o`, runs `MODPOST` to generate `hello.mod.c` (`vermagic`), and links `hello.ko`.

6. **What do `__init` and `__exit` do internally?**
   - **Answer:** They are compiler attributes (`__attribute__((__section__(...)))`) that place functions into special ELF sections (`.init.text` and `.exit.text`). After `module_init` completes, the kernel frees `.init.text` memory. If a module is compiled directly into the kernel (`obj-y`) or module unloading is disabled, `.exit.text` is discarded at link/load time.

7. **Why can't you use floating-point arithmetic in kernel modules?**
   - **Answer:** Saving and restoring the CPU's FPU (Floating-Point Unit) registers on every userspace-to-kernelspace transition (system call or interrupt) would add significant performance overhead. Therefore, the kernel leaves FPU state untouched; using `float`/`double` in kernel code would corrupt the userspace process's FPU registers.

8. **What is `current` in Linux kernel code, and how does it work on SMP systems?**
   - **Answer:** `current` is a macro (from `<asm/current.h>`) that evaluates to a `struct task_struct *` pointing to the currently executing process on the current CPU. It is not a single global variable (which would fail on multi-CPU SMP systems); instead, it uses an architecture-specific fast lookup (e.g., per-CPU variable or masking the kernel stack pointer).

---

## Advanced Questions (with detailed answers)

9. **What happens inside `sys_init_module()` when `insmod` loads a module?**
   - **Answer:** `sys_init_module()` (in `kernel/module.c`) allocates kernel memory via `vmalloc()`, copies the module's ELF sections from userspace, verifies `vermagic` and symbol CRCs, resolves undefined symbols against the Kernel Symbol Table, and invokes the module's `init` function.

10. **Why is `goto` considered good practice in kernel initialization error handling?**
    - **Answer:** The kernel does not automatically track or roll back resources registered by a module if `init` fails partway through. Using `goto` to jump to layered cleanup labels (`fail_those` → `fail_that` → `fail_this`) avoids deeply nested `if/else` blocks, minimizes code duplication, and cleanly unregisters only the resources that were actually acquired in reverse order.

11. **Explain a module-loading race condition and how to prevent it.**
    - **Answer:** As soon as `my_init()` calls a registration function (e.g., `register_chrdev()`), other kernel subsystems or userspace processes can immediately invoke the module's callbacks—even while `my_init()` is still running. To prevent crashes, always initialize all internal data structures, locks, and hardware state **before** calling any `register_*()` function.

---

## Scenario-Based Questions (with detailed answers)

12. **Scenario:** You compile `hello.ko` on your laptop (kernel `6.1.0-18`) and copy it to a test server running `6.1.0-17`. When you run `insmod hello.ko`, you get `Invalid module format`. Why, and how do you fix it?
    - **Answer:** `vermagic.o` embedded `6.1.0-18` into `hello.ko`, which does not match the running kernel `6.1.0-17`. Fix it by compiling `hello.ko` against the exact kernel headers/build tree of `6.1.0-17` (`make KERNELDIR=/path/to/6.1.0-17/build`).

13. **Scenario:** A junior developer writes `my_cleanup()` and marks it `__exit`, then calls `my_cleanup()` from `my_init()` when an allocation fails. What is the bug?
    - **Answer:** If the module is ever built into the kernel (`obj-y`) or compiled with `CONFIG_MODULE_UNLOAD=n`, the linker discards `.exit.text`. Calling an `__exit` function from `my_init()` will cause a linker error or jump to unmapped memory. Remove `__exit` from `my_cleanup()` if it is called from non-exit code.

---

## Common Misconceptions to Avoid
- Thinking `rmmod` can always unload a module (it fails if refcount > 0 or `CONFIG_MODULE_UNLOAD=n`).
- Assuming `module_param(..., S_IRUGO | S_IWUSR)` notifies your driver when changed via `sysfs` (it does not; the variable changes silently).
- Declaring large buffers (e.g., `char buf[4096];`) as local variables on the tiny 4–8 KB kernel stack.

## Key Points Interviewers Test
- User Space vs. Kernel Space, Process Context vs. Interrupt Context.
- `insmod` vs. `modprobe`, `EXPORT_SYMBOL` vs. `EXPORT_SYMBOL_GPL`.
- `goto` error-handling pattern and initialization race conditions.
- Kernel constraints: no `libc`, no FPU, small stack, mandatory cleanup.
