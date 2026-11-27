# Chapter 18 Quick Revision Sheet — TTY Drivers

## Key Definitions
- **TTY Core:** Kernel subsystem below VFS char layer managing terminal/serial I/O.
- **Line Discipline (`tty_ldisc`):** Formats data between TTY core and TTY driver (`N_TTY`, PPP, Bluetooth).
- **Flip Buffer (`tty_flip_buffer`):** Double-buffered RX queue; driver pushes bytes in, TTY core drains to user space.

## Important APIs
- `struct tty_driver *alloc_tty_driver(int lines)` — Allocate `tty_driver` (modern: `tty_alloc_driver`).
- `void put_tty_driver(struct tty_driver *driver)` — Free unregistered `tty_driver`.
- `void tty_set_operations(struct tty_driver *driver, struct tty_operations *op)` — Attach callbacks.
- `int tty_register_driver(struct tty_driver *driver)` / `tty_unregister_driver(...)` — Register/unregister driver.
- `void tty_register_device(struct tty_driver *driver, unsigned minor, struct device *device)` / `tty_unregister_device(...)` — Register/unregister minor device.
- `void tty_insert_flip_char(struct tty_struct *tty, unsigned char ch, char flag)` — Insert RX byte (`TTY_NORMAL`, `TTY_BREAK`, `TTY_FRAME`, `TTY_PARITY`, `TTY_OVERRUN`).
- `void tty_flip_buffer_push(struct tty_struct *tty)` — Flush flip buffer to user space.
- `int tty_get_baud_rate(struct tty_struct *tty)` — Decode baud rate from `termios`.

## Important Data Structures
- `struct tty_driver`: `owner`, `driver_name`, `name`, `major`, `minor_start`, `num`, `type`, `subtype`, `init_termios`, `flags`.
- `struct tty_operations`: `open`, `close`, `write`, `put_char`, `write_room`, `chars_in_buffer`, `flush_chars`, `wait_until_sent`, `flush_buffer`, `ioctl`, `set_termios`, `tiocmget`, `tiocmset`, `throttle`, `unthrottle`, `stop`, `start`, `hangup`, `break_ctl`.
- `struct tty_struct`: `flags`, `flip`, `ldisc`, `write_wait`, `termios`, `stopped`, `hw_stopped`, `low_latency`, `closing`, `driver_data`.

## Important Commands / Files
- `cat /proc/tty/drivers` — List registered TTY drivers.
- `/proc/tty/driver/<name>` — Per-driver status (via `read_proc`/`write_proc`).
- `/sys/class/tty/<dev>/dev` — Major:minor number in `sysfs`.

## Critical Concepts
- **No `read()` callback:** RX is push-based via flip buffers.
- **`write()` context:** Can be called in interrupt context — never sleep! Must not return `0` when called with `count == 1` as `put_char()` fallback.
- **`set_termios()`:** Always check `if (old_termios)` before dereferencing.
- **`ioctl()`:** Return `-ENOIOCTLCMD` for unknown commands; use `wait_queue_head_t` for `TIOCMIWAIT`.

## Chapter at a Glance
```mermaid
flowchart LR
    A["alloc_tty_driver"] --> B["tty_set_operations"]
    B --> C["tty_register_driver"]
    C --> D["tty_register_device"]
    D --> E["open / write / set_termios"]
    E --> F["RX: tty_insert_flip_char + tty_flip_buffer_push"]
```
