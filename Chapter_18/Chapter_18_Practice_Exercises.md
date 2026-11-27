# Chapter 18 Practice Exercises — TTY Drivers

## Conceptual Questions
1. Explain the three-layer architecture of the Linux TTY subsystem and the responsibility of each layer.
2. Why does `struct tty_driver` have both `driver_name` and `name`? Where does each appear?
3. What is the purpose of `TTY_DRIVER_REAL_RAW` and `TTY_DRIVER_NO_DEVFS`?

## Code-Based Questions
4. Write the initialization sequence for `struct tty_driver` supporting 4 minor devices, major number `240`, node name `"mytty"`, and `9600 8N1` default settings.
5. Write a loop that safely pushes `len` bytes from a hardware RX buffer `buf` into a TTY's flip buffer, checking for `TTY_FLIPBUF_SIZE`.

## Debugging Exercises
6. **Bug Hunt:** Spot the bug in this `set_termios` snippet:
```c
static void my_set_termios(struct tty_struct *tty, struct termios *old_termios)
{
    if (tty->termios->c_cflag == old_termios->c_cflag)
        return;
    /* ... */
}
```
7. **Bug Hunt:** A driver's `ioctl` returns `-EINVAL` for unrecognized commands. Why do standard TTY ioctls like `TCGETS` stop working?

## Practical Linux Exercises
8. Inspect `/proc/tty/drivers` and `/sys/class/tty/` on your Linux machine to identify the major/minor numbers of `/dev/ttyS0` and `/dev/pts`.

---

## Solutions and Explanations
1. **TTY Core** (VFS char interface & buffering) ↔ **Line Discipline** (data formatting/protocols like `N_TTY`, PPP) ↔ **TTY Driver** (hardware I/O).
2. `driver_name` appears in `/proc/tty/drivers` and `sysfs`; `name` is the `/dev/` node prefix (e.g., `ttyS` → `/dev/ttyS0`).
3. `TTY_DRIVER_REAL_RAW` guarantees parity/break notifications so the line discipline can process data faster. `TTY_DRIVER_NO_DEVFS` defers device node creation until `tty_register_device()` is called.
4. Allocate with `alloc_tty_driver(4)`, set `owner = THIS_MODULE`, `driver_name`, `name = "mytty"`, `major = 240`, `type = TTY_DRIVER_TYPE_SERIAL`, `subtype = SERIAL_TYPE_NORMAL`, `init_termios = tty_std_termios`, `init_termios.c_cflag = B9600 | CS8 | CREAD | HUPCL | CLOCAL`, call `tty_set_operations()`, then `tty_register_driver()`.
5.
```c
for (i = 0; i < len; ++i) {
    if (tty->flip.count >= TTY_FLIPBUF_SIZE)
        tty_flip_buffer_push(tty);
    tty_insert_flip_char(tty, buf[i], TTY_NORMAL);
}
tty_flip_buffer_push(tty);
```
6. `old_termios` can be `NULL`; dereferencing it without `if (old_termios)` causes a kernel panic.
7. Returning `-EINVAL` aborts ioctl processing; the driver must return `-ENOIOCTLCMD` so the TTY core can handle generic TTY ioctls.
8. Run `cat /proc/tty/drivers` and `ls -l /sys/class/tty/`.
