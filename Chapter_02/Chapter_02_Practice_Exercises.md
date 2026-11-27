# Chapter 2 Practice Exercises — Building and Running Modules

## Conceptual Questions
1. Why must a kernel module's `exit` function undo everything its `init` function set up, whereas a userspace program can often exit without freeing every `malloc()`?
2. List the five sources of concurrency in the Linux kernel mentioned in Chapter 2.
3. What is `vermagic.o`, and what three categories of information does it store?
4. When would you choose to write a **userspace driver** (e.g., using `libusb`) instead of a kernel module, and what are two things a userspace driver **cannot** do?

## Code-Based Questions
5. **Spot the Bug:** What is wrong with the following `printk` call?
   ```c
   printk(KERN_ALERT, "Device %d initialized\n", dev_num);
   ```
6. **Write a Module:** Write a minimal kernel module `greet.c` that accepts two parameters: `name` (a `charp`, default `"Kernel"`) and `count` (an `int`, default `1`), both world-readable in `sysfs`. In `init`, print `"Hello, <name>"` `count` times.

## Debugging Exercises
7. **Build Failure:** You run `make` in your module directory and get:
   `make: *** /lib/modules/5.15.0-generic/build: No such file or directory. Stop.`
   What is missing on your system, and how do you fix it?
8. **Unload Failure:** You run `sudo rmmod my_driver` and get `rmmod: ERROR: Module my_driver is in use`. What does this mean, and how can you check which module or process is using it?

## Practical Linux Exercises
9. Run `lsmod` and `cat /proc/modules` on your Linux system. Compare the columns of both outputs.
10. Inspect `/sys/module/` for any loaded module (e.g., `ls /sys/module/usbcore/parameters/` if present) to see how module parameters are exposed in `sysfs`.

## Scenario-Based Questions
11. You are writing a driver that must compile on both Linux 2.6.10 and 2.6.18, where an API changed in 2.6.15. Using `<linux/version.h>` macros, write the `#if` preprocessor check to handle this cleanly.

---

## Solutions and Explanations

1. **Answer:** Userspace processes run in their own virtual address space; when a process exits, the OS reclaims all its memory and closes its file descriptors. Kernel modules share the single global kernel address space; leaked memory or registered callbacks remain in the kernel until reboot, potentially causing crashes.
2. **Answer:** (1) Multiple user processes, (2) Asynchronous hardware interrupts (IRQs), (3) Software timers/deferred work, (4) Symmetric Multiprocessing (SMP), (5) Kernel preemption.
3. **Answer:** `vermagic.o` is an object file from the kernel build tree linked into every `.ko` module. It stores: (1) target kernel version, (2) compiler (GCC) version, and (3) critical kernel configuration options (e.g., `SMP`, `PREEMPT`).
4. **Answer:** Choose userspace for prototyping new hardware, avoiding GPL issues, or using `libc`/debuggers (e.g., `libusb`, SANE). A userspace driver **cannot** handle hardware interrupts directly and **cannot** implement network interfaces or block devices.
5. **Answer:** There is an extra comma after `KERN_ALERT`. `KERN_ALERT` is a string macro meant to be concatenated with the format string: `printk(KERN_ALERT "Device %d initialized\n", dev_num);`.
6. **Answer:**
   ```c
   #include <linux/init.h>
   #include <linux/module.h>
   #include <linux/moduleparam.h>
   #include <linux/stat.h>

   MODULE_LICENSE("GPL");

   static char *name = "Kernel";
   static int count = 1;

   module_param(name, charp, S_IRUGO);
   module_param(count, int, S_IRUGO);

   static int __init greet_init(void)
   {
       int i;
       for (i = 0; i < count; i++)
           printk(KERN_INFO "Hello, %s\n", name);
       return 0;
   }

   static void __exit greet_exit(void)
   {
       printk(KERN_INFO "Goodbye, %s\n", name);
   }

   module_init(greet_init);
   module_exit(greet_exit);
   ```
7. **Answer:** The kernel headers / configured kbuild tree for the running kernel is not installed. On Debian/Ubuntu, install it with `sudo apt install linux-headers-$(uname -r)`.
8. **Answer:** The module's reference count is greater than 0 (either another module depends on it, or a userspace process has its device file open). Check `lsmod | grep my_driver` to see the refcount and dependent modules.
9. **Answer:** `lsmod` formats `/proc/modules` into readable columns: `Module`, `Size`, and `Used by` (refcount + dependent modules).
10. **Answer:** Each readable parameter appears as a file under `/sys/module/<module_name>/parameters/<param_name>` that can be read with `cat`.
11. **Answer:**
    ```c
    #include <linux/version.h>
    #if LINUX_VERSION_CODE < KERNEL_VERSION(2, 6, 15)
        /* Old API */
    #else
        /* New API */
    #endif
    ```
