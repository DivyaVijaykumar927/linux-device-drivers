# Chapter 14 Practice Exercises — The Linux Device Model

## Conceptual Questions
1. Explain the four main responsibilities of `struct kobject`.
2. What is the difference between `struct kobj_type` and `struct kset`?
3. Why does `struct cdev` contain both a `struct kobject` and a `struct module *owner`?
4. What happens if `parent` is `NULL` when `kobject_add()` is called on a `kobject` that belongs to a `kset`?
5. Why does `driver_unregister()` call `down(&drv->unload_sem); up(&drv->unload_sem);` before returning?

## Code-Based Questions
6. Write a `release()` function for `struct my_dev { int id; struct kobject kobj; };` using `container_of()`.
7. Declare a read-only `sysfs` device attribute named `status` using `DEVICE_ATTR` that prints `"ready\n"`.
8. Spot the bug in this `sysfs` `store()` method:
   ```c
   static ssize_t my_store(struct device *dev, const char *buf, size_t count)
   {
       int val = simple_strtol(buf, NULL, 10);
       my_hw_write_reg(val);
       return 0;
   }
   ```

## Debugging Exercises
9. **Kernel Oops on `rmmod`:** You wrote a driver with a `struct device`, registered it with `device_register()`, and in `module_exit()` you called `device_unregister(&my_dev->dev); kfree(my_dev);`. When a user-space script holds `/sys/devices/.../my_attr` open during `rmmod`, the kernel panics. Why, and how do you fix it?
10. **Deadlock in Bus Iteration:** Your bus driver calls `bus_for_each_dev()` to find a device, and inside the callback it calls `device_unregister(dev)`. The kernel hangs. Explain why.

## Practical Linux Exercises
11. Run `tree /sys/bus/pci` (or `ls -la /sys/bus/pci/devices` and `/sys/bus/pci/drivers`) on your Linux machine and trace where the symlinks point in `/sys/devices`.
12. Inspect `/sys/class/net` and `/sys/class/tty` to see how `dev` attributes and `device` symlinks are structured for `udev`.

---

## Solutions and Explanations

1. **Four responsibilities of `kobject`:** (1) Reference counting, (2) `sysfs` directory representation, (3) Data structure glue/hierarchy (`parent`, `kset`), (4) Hotplug (`uevent`) event generation.
2. **`kobj_type` vs `kset`:** `kobj_type` defines the *behavior/type* of a `kobject` (`release()`, `sysfs_ops`, `default_attrs`). `kset` is a *container/collection* of `kobject`s (and embeds its own `kobject`).
3. **`cdev` having `kobj` and `owner`:** `kobject_get()` only protects the `cdev` memory; `try_module_get(owner)` ensures the kernel module containing the `cdev` code cannot be unloaded while the `cdev` is in use.
4. **If `parent` is `NULL`:** `kobject_add()` sets `kobj->parent` to `&kobj->kset->kobj`, placing the `sysfs` directory inside the `kset`'s directory.
5. **`unload_sem` in `driver_unregister()`:** It blocks until all reference counts on the driver drop to 0, ensuring no devices or `sysfs` users still reference the driver before `rmmod` unloads the module's code from memory.
6. **Release function:**
   ```c
   void my_dev_release(struct kobject *kobj)
   {
       struct my_dev *mdev = container_of(kobj, struct my_dev, kobj);
       kfree(mdev);
   }
   ```
7. **`DEVICE_ATTR`:**
   ```c
   static ssize_t show_status(struct device *dev, char *buf)
   {
       return snprintf(buf, PAGE_SIZE, "ready\n");
   }
   static DEVICE_ATTR(status, S_IRUGO, show_status, NULL);
   ```
8. **Bugs in `my_store()`:** (1) It does not validate the input (e.g., checking `endp` or range), and (2) it returns `0` instead of `count` (returning `0` causes user-space `write()` to loop infinitely retrying the write!).
9. **Oops on `rmmod`:** `kfree(my_dev)` in `module_exit()` freed the memory while user space still held a reference via the open `sysfs` file. Fix: Move `kfree(my_dev)` into `my_dev->dev.release` and do not free it in `module_exit()`.
10. **Deadlock:** `bus_for_each_dev()` holds the bus's `rwsem` lock. `device_unregister()` also tries to acquire the same lock to remove the device from the bus list, causing a self-deadlock.
