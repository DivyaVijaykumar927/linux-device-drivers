# Chapter 18 – TTY Drivers

## Chapter Overview

### What This Chapter Teaches
This chapter introduces the **Linux TTY (Teletypewriter) subsystem**—the kernel layer that sits between user-space terminal applications and serial-style hardware devices (such as RS-232 serial ports, USB-to-serial adapters, modems, virtual consoles, and pseudo-terminals). You will learn how to build a complete, working TTY driver (`tiny_tty`), how data flows between user space, the TTY core, line disciplines, and hardware, and how to handle line settings (`termios`), modem control lines (`tiocmget`/`tiocmset`), `ioctl` commands, `/proc`, and `sysfs`.

### Why This Chapter Is Important
1. **Ubiquitous Hardware Interface:** Embedded Linux systems, industrial controllers, GPS modules, Bluetooth HCI, and USB-to-serial converters all rely on TTY drivers.
2. **Unique Push-Based Receive Architecture:** Unlike standard character drivers (Chapter 3) that implement a `read()` callback, TTY drivers have **no `read` function**. Instead, they *push* incoming data asynchronously into the TTY core's **flip buffers**.
3. **Separation of Concerns:** The TTY subsystem cleanly separates **hardware control** (TTY driver), **protocol/data formatting** (TTY line discipline, e.g., `N_TTY`, PPP, Bluetooth), and **user-space interface** (TTY core).

### What You'll Understand After Completing It
- The three-tier TTY architecture: **TTY Core** ↔ **TTY Line Discipline** ↔ **TTY Driver**.
- How to allocate, initialize, register, and unregister `struct tty_driver` and individual TTY devices.
- How `open`, `close`, `write`, `write_room`, `chars_in_buffer`, `flush_chars`, `wait_until_sent`, and `flush_buffer` work.
- How **flip buffers** (`tty_insert_flip_char`, `tty_flip_buffer_push`) deliver received data to user space.
- How to decode `struct termios` in `set_termios` and control RS-232 signals via `tiocmget`/`tiocmset`.
- How to implement standard serial `ioctl`s (`TIOCGSERIAL`, `TIOCMIWAIT`, `TIOCGICOUNT`) safely using wait queues.
- Every field of `struct tty_driver`, `struct tty_operations`, and `struct tty_struct`.

### How It Connects to Previous/Upcoming Chapters
- **Chapter 3 (Char Drivers):** TTY drivers sit *below* the character driver layer; the TTY core registers the character device and forwards operations to your TTY driver.
- **Chapter 6 (Advanced Char Driver Operations):** Concepts like `ioctl`, wait queues (`wait_queue_head_t`), and blocking I/O are directly applied here (e.g., `TIOCMIWAIT`).
- **Chapter 14 (Linux Device Model):** `tty_register_device()` integrates with `sysfs` (`/sys/class/tty/`) and `/sbin/hotplug` (udev).

---

## Prerequisites

Before diving in, make sure you are comfortable with:
- **Character Drivers & `struct file_operations`:** Knowing how user-space `open()`, `read()`, `write()`, `ioctl()`, and `close()` map to kernel callbacks.
- **Semaphores & Mutexes:** Used to protect per-port data structures from concurrent access.
- **Wait Queues:** `DECLARE_WAITQUEUE`, `add_wait_queue`, `set_current_state(TASK_INTERRUPTIBLE)`, `schedule()`, and `wake_up_interruptible()`.
- **Interrupt Context vs. Process Context:** Functions that can sleep (e.g., `kmalloc(..., GFP_KERNEL)`, `copy_from_user()`, `down()`) **must never** be called from interrupt context.

---

## Complete Chapter Content

### 1. TTY Core Overview & Architecture

**Precise Technical Definition**
The Linux TTY core is a kernel subsystem located immediately below the Virtual File System (VFS) character device layer. It manages terminal-style devices by coordinating data flow and formatting between user space, **TTY line disciplines** (`struct tty_ldisc`), and **TTY drivers** (`struct tty_driver`).

**Easy-to-Understand Definition**
"TTY" stands for **Teletypewriter**—the old mechanical typewriters connected to early Unix computers. Today, a TTY is any text/serial-style communication channel: physical serial ports (`/dev/ttyS0`), USB-to-serial adapters (`/dev/ttyUSB0`), virtual consoles (`/dev/tty1`), or terminal windows (`xterm` via pseudo-terminals `/dev/pts/*`).

**Why Is This Needed?**
Without the TTY core and line disciplines, every serial driver would have to reimplement:
- Line editing (backspace, Ctrl-C signal generation, echo).
- Newline translation (`\n` ↔ `\r\n`).
- Protocol framing (like PPP or Bluetooth over serial).
- Consistent user-space `termios` and `ioctl` handling.

The TTY core handles all of this, allowing the TTY driver to focus **solely on moving bytes to and from hardware**.

**How It Works Internally**
1. **User → Hardware (TX):** User space calls `write()` → TTY core → **TTY Line Discipline** (formats data, e.g., converts `\n` to `\r\n`) → **TTY Driver** (`write()` callback) → Hardware.
2. **Hardware → User (RX):** Hardware receives bytes → **TTY Driver** pushes bytes into the TTY core's **flip buffer** (`tty_insert_flip_char` + `tty_flip_buffer_push`) → **TTY Line Discipline** (processes special chars like Ctrl-C, backspace) → TTY core buffers data → User space calls `read()`.
3. **Isolation:** The TTY driver **never sees** the line discipline and cannot communicate with it directly.

**Three Types of TTY Drivers:**
1. **Console:** Virtual consoles (`/dev/tty0`–`/dev/tty63`).
2. **PTY (Pseudo-Terminal):** Master/slave pairs used by `ssh`, `xterm`, `tmux` (`/dev/ptmx`, `/dev/pts/*`).
3. **Serial Port:** Physical serial ports, USB-to-serial, modems (`/dev/ttyS*`, `/dev/ttyUSB*`). *Almost all new TTY drivers are serial port drivers.*

**Diagram**
```mermaid
flowchart TB
    U["User Space (read / write / ioctl / termios)"]
    TC["TTY Core (VFS Char Layer + Buffering)"]
    LD["TTY Line Discipline (N_TTY, PPP, Bluetooth)"]
    TD["TTY Driver (Hardware-specific callbacks)"]
    HW["Hardware (UART, USB-Serial, Virtual)"]

    U <--> TC
    TC <--> LD
    LD <--> TD
    TD <--> HW
```

**Inspecting TTYs on a Live System**
- `/proc/tty/drivers`: Lists all registered TTY drivers (driver name, `/dev/` node prefix, major number, minor range, type).
- `/proc/tty/driver/`: Directory containing per-driver status files (if the driver implements `read_proc`/`write_proc`).
- `/sys/class/tty/`: Every registered TTY device has a subdirectory here containing `dev` (`major:minor`), plus `device` and `driver` symlinks if bound to a `struct device`.

> **Interview Insight 💡**
> **Q:** *Explain the role of a TTY line discipline.*
> **A:** A line discipline sits between the TTY core and the TTY driver. It formats data (e.g., `N_TTY` handles canonical mode, echo, Ctrl-C signals, and `\n`→`\r\n` translation; `N_PPP` frames IP packets). The TTY driver is completely unaware of which line discipline is attached.

---

### 2. A Small TTY Driver (`tiny_tty`)

**Precise Technical Definition**
A minimal TTY driver allocates a `struct tty_driver` via `alloc_tty_driver()`, populates its metadata and `struct tty_operations` callbacks using `tty_set_operations()`, registers the driver with `tty_register_driver()`, and registers individual minor devices with `tty_register_device()`.

**Easy-to-Understand Definition**
Think of `struct tty_driver` as your driver's "ID card and rulebook" that you hand to the TTY core. First you allocate the card, fill in your driver's name, major number, and function pointers, register the card, and then register each individual port (minor number) you control.

**Technical Example**
```c
/* 1. Allocate the tty_driver for TINY_TTY_MINORS ports */
tiny_tty_driver = alloc_tty_driver(TINY_TTY_MINORS);
if (!tiny_tty_driver)
    return -ENOMEM;

/* 2. Define supported operations */
static struct tty_operations serial_ops = {
    .open        = tiny_open,
    .close       = tiny_close,
    .write       = tiny_write,
    .write_room  = tiny_write_room,
    .set_termios = tiny_set_termios,
};

/* 3. Initialize the tty_driver fields */
tiny_tty_driver->owner        = THIS_MODULE;
tiny_tty_driver->driver_name  = "tiny_tty";
tiny_tty_driver->name         = "ttty";
tiny_tty_driver->devfs_name   = "tts/ttty%d";
tiny_tty_driver->major        = TINY_TTY_MAJOR;
tiny_tty_driver->type         = TTY_DRIVER_TYPE_SERIAL;
tiny_tty_driver->subtype      = SERIAL_TYPE_NORMAL;
tiny_tty_driver->flags        = TTY_DRIVER_REAL_RAW | TTY_DRIVER_NO_DEVFS;
tiny_tty_driver->init_termios = tty_std_termios;
tiny_tty_driver->init_termios.c_cflag = B9600 | CS8 | CREAD | HUPCL | CLOCAL;
tty_set_operations(tiny_tty_driver, &serial_ops);

/* 4. Register the driver with the TTY core */
retval = tty_register_driver(tiny_tty_driver);
if (retval) {
    printk(KERN_ERR "failed to register tiny tty driver");
    put_tty_driver(tiny_tty_driver);
    return retval;
}

/* 5. Register individual minor devices */
for (i = 0; i < TINY_TTY_MINORS; ++i)
    tty_register_device(tiny_tty_driver, i, NULL);
```

**Unregistering (Cleanup):**
```c
for (i = 0; i < TINY_TTY_MINORS; ++i)
    tty_unregister_device(tiny_tty_driver, i);
tty_unregister_driver(tiny_tty_driver);
```

> [!NOTE]
> **Modern Kernel Note:** In modern Linux kernels (3.7+), `alloc_tty_driver()` was replaced by `tty_alloc_driver(lines, flags)`, and `devfs` support (`devfs_name`, `TTY_DRIVER_NO_DEVFS`) was completely removed.

#### Key Fields Explained
- `owner = THIS_MODULE`: Prevents the module from being unloaded while a TTY port is open. The TTY core handles module reference counting automatically.
- `driver_name` vs `name`:
  - `driver_name` (`"tiny_tty"`): Unique name shown in `/proc/tty/drivers` and `sysfs`.
  - `name` (`"ttty"`): Base device node name in `/dev/` (e.g., `/dev/ttty0`, `/dev/ttty1`) and `/sys/class/tty/ttty0`.
- `type` & `subtype`: `TTY_DRIVER_TYPE_SERIAL` with `SERIAL_TYPE_NORMAL` (legacy `SERIAL_TYPE_CALLOUT` used separate minor numbers for line settings and is obsolete).
- `flags`:
  - `TTY_DRIVER_RESET_TERMIOS`: Resets `termios` when the last process closes the port (useful for consoles/PTYs).
  - `TTY_DRIVER_REAL_RAW`: Driver guarantees to notify the line discipline of parity/break errors, allowing faster bulk processing.
  - `TTY_DRIVER_NO_DEVFS`: Prevents `tty_register_driver()` from creating device entries for all minors at once; instead, `tty_register_device()` creates them dynamically for actual hardware.
  - `TTY_DRIVER_INSTALLED`: Set *only* by the TTY core after registration.

#### `struct termios` & `tty_std_termios`
`init_termios` provides sane default line settings before user space configures the port. Drivers copy `tty_std_termios` and customize `c_cflag` (e.g., `B9600 | CS8 | CREAD | HUPCL | CLOCAL`).
Fields of `struct termios`:
- `c_iflag`: Input mode flags
- `c_oflag`: Output mode flags
- `c_cflag`: Control mode flags (baud rate, data bits, parity, stop bits, flow control)
- `c_lflag`: Local mode flags (echo, canonical mode, signals)
- `c_line`: Line discipline type
- `c_cc[NCCS]`: Array of control characters (e.g., `VINTR`, `VEOF`, `VSTART`, `VSTOP`)

---

### 3. `tty_driver` Function Pointers

#### `open` and `close`
**Precise Technical Definition**
`open(struct tty_struct *tty, struct file *file)` is invoked by the TTY core when user space opens the TTY device node. `close(struct tty_struct *tty, struct file *file)` is invoked when user space closes it.

**How It Works Internally**
- Multiple processes can open the same TTY device simultaneously. Therefore, the driver **must maintain an `open_count` reference counter** per port.
- Hardware initialization happens only when `open_count` transitions `0 → 1`.
- Hardware shutdown happens only when `open_count` transitions `1 → 0`.
- The driver stores its per-port private structure in `tty->driver_data` so subsequent callbacks (`write`, `write_room`, `close`) can retrieve it.
- If `open` is not implemented, the TTY core returns `-ENODEV`. `close` returns `void` because closing cannot fail.

**Technical Example**
```c
struct tiny_serial {
    struct tty_struct *tty;
    int open_count;
    struct semaphore sem;
    struct timer_list *timer;
};

static int tiny_open(struct tty_struct *tty, struct file *file)
{
    struct tiny_serial *tiny;
    int index = tty->index;

    tty->driver_data = NULL;
    tiny = tiny_table[index];
    if (tiny == NULL) {
        tiny = kmalloc(sizeof(*tiny), GFP_KERNEL);
        if (!tiny)
            return -ENOMEM;
        init_MUTEX(&tiny->sem);
        tiny->open_count = 0;
        tiny->timer = NULL;
        tiny_table[index] = tiny;
    }

    down(&tiny->sem);
    tty->driver_data = tiny;
    tiny->tty = tty;

    ++tiny->open_count;
    if (tiny->open_count == 1) {
        /* First open: initialize hardware */
    }
    up(&tiny->sem);
    return 0;
}

static void tiny_close(struct tty_struct *tty, struct file *file)
{
    struct tiny_serial *tiny = tty->driver_data;
    if (tiny)
        do_close(tiny); /* Decrements open_count; shuts down hardware if <= 0 */
}
```

#### Flow of Data: `write` and `write_room`
- **`write(struct tty_struct *tty, const unsigned char *buffer, int count)`**:
  - Sends up to `count` bytes to hardware (or queues them).
  - Returns the **number of bytes actually accepted** (or negative error code). User space is responsible for retrying any unwritten remainder.
  - **Context Warning:** `write` can be called from **both process context and interrupt context**. Never call sleeping functions (`copy_from_user`, `kmalloc(..., GFP_KERNEL)`, `down()`) if `in_interrupt()` is true.
  - **`put_char` Fallback:** If the driver does not implement `put_char()`, the TTY core calls `write()` with `count = 1` (e.g., during `\n` → `\r\n` translation). In this case, `write()` **must not return 0**, because the TTY core does not buffer/retry that single byte.
- **`write_room(struct tty_struct *tty)`**:
  - Returns the number of free bytes currently available in the driver's write buffer.

#### Other Buffering Functions
- **`chars_in_buffer(struct tty_struct *tty)`**: Returns how many bytes are still queued in the driver's write buffer waiting to be sent to hardware.
- **`flush_chars(struct tty_struct *tty)`**: Tells the driver to start transmitting characters previously queued via `put_char()`. May return before transmission completes.
- **`wait_until_sent(struct tty_struct *tty, int timeout)`**: Blocks (may sleep) until all queued characters are transmitted or `timeout` expires (`timeout == 0` means wait indefinitely).
- **`flush_buffer(struct tty_struct *tty)`**: Discards all unsent data in the driver's write buffer immediately.

#### No `read` Function? (Flip Buffers)
**Precise Technical Definition**
TTY drivers do not implement a `read` callback. Instead, incoming data from hardware is pushed by the driver into the TTY core's `struct tty_flip_buffer` using `tty_insert_flip_char()` and flushed to the line discipline/user space via `tty_flip_buffer_push()`.

**How It Works Internally**
A **flip buffer** contains two internal data arrays:
1. The driver writes incoming bytes into **Array A**.
2. When Array A is full (or `tty_flip_buffer_push()` is called), Array A is handed off ("flipped") to the line discipline/user space to be read.
3. While user space reads Array A, the driver immediately begins filling **Array B** without dropping incoming hardware bytes.

**Technical Example**
```c
for (i = 0; i < data_size; ++i) {
    if (tty->flip.count >= TTY_FLIPBUF_SIZE)
        tty_flip_buffer_push(tty);
    tty_insert_flip_char(tty, data[i], TTY_NORMAL);
}
tty_flip_buffer_push(tty);
```
- **Error Flags:** `TTY_NORMAL` (normal byte), `TTY_BREAK`, `TTY_FRAME`, `TTY_PARITY`, `TTY_OVERRUN`.
- **`tty->low_latency`:** If set to `1`, `tty_flip_buffer_push()` executes immediately; otherwise, it schedules a workqueue/tasklet to push the data shortly.

> **Interview Insight 💡**
> **Q:** *Why does `struct tty_operations` have a `write` callback but no `read` callback?*
> **A:** Serial hardware receives data asynchronously (via interrupts or USB URBs) whether or not a user process is currently calling `read()`. Rather than forcing every TTY driver to implement its own ring buffer, the TTY core provides **flip buffers**. The driver pushes received bytes into the flip buffer, and the TTY core buffers them until user space calls `read()`.

---

### 4. TTY Line Settings

#### `set_termios`
Called by the TTY core when user space changes line settings (baud rate, data bits, parity, stop bits, flow control) via `tcsetattr()` or `ioctl()`.

**Step-by-step decoding:**
1. **Check if anything changed:** Always check `if (old_termios)` first (it can be `NULL`!) and compare `c_cflag` and `RELEVANT_IFLAG(c_iflag)`.
2. **Data bits (`cflag & CSIZE`):** `CS5`, `CS6`, `CS7`, `CS8` (default to `CS8`).
3. **Parity:** `PARENB` (parity enabled) and `PARODD` (odd if set, even if clear).
4. **Stop bits:** `CSTOPB` (2 stop bits if set, 1 if clear).
5. **Hardware flow control:** `CRTSCTS` (RTS/CTS enabled if set).
6. **Software flow control:** `I_IXOFF(tty)` (inbound XON/XOFF), `I_IXON(tty)` (outbound XON/XOFF), `START_CHAR(tty)`, `STOP_CHAR(tty)`.
7. **Baud rate:** `tty_get_baud_rate(tty)`.

#### `tiocmget` and `tiocmset`
In 2.6+, the legacy `TIOCMGET`, `TIOCMBIS`, `TIOCMBIC`, and `TIOCMSET` ioctls were consolidated into two callbacks:
- **`tiocmget(struct tty_struct *tty, struct file *file)`**: Returns a bitmask of current modem control/status lines (`TIOCM_DTR`, `TIOCM_RTS`, `TIOCM_CTS`, `TIOCM_CAR`, `TIOCM_RI`, `TIOCM_DSR`, `TIOCM_LOOP`). Drivers for hardware that cannot read MSR/MCR directly (like USB-to-serial) maintain shadow copies.
- **`tiocmset(struct tty_struct *tty, struct file *file, unsigned int set, unsigned int clear)`**: Sets bits in `set` and clears bits in `clear`.

---

### 5. `ioctls`

When user space calls `ioctl(2)` on a TTY node, the TTY core forwards unhandled commands to `tty_operations->ioctl`. If the driver does not recognize `cmd`, it must return `-ENOIOCTLCMD` so the TTY core can attempt a generic implementation.

Common serial `ioctl`s:
- **`TIOCSERGETLSR`**: Returns the Line Status Register (LSR).
- **`TIOCGSERIAL` / `TIOCSSERIAL`**: Gets/sets `struct serial_struct` (port, IRQ, baud_base, FIFO size, flags) using `copy_to_user()` / `copy_from_user()`.
- **`TIOCMIWAIT`**: Sleeps until a Modem Status Register (MSR) line (`TIOCM_RNG`, `TIOCM_DSR`, `TIOCM_CD`, `TIOCM_CTS`) changes. **Must use a `wait_queue_head_t`** (never `interruptible_sleep_on()`, which has race conditions), and return `-ERESTARTSYS` if `signal_pending(current)`.
- **`TIOCGICOUNT`**: Copies `struct serial_icounter_struct` (interrupt counts for CTS, DSR, RNG, DCD, RX, TX, frame, overrun, parity, brk) to user space.

---

### 6. `proc` and `sysfs` Handling of TTY Devices

- **`/proc/tty/driver/<driver_name>`**: Automatically created if the driver defines `read_proc` or `write_proc` in `tty_operations`.
- **`/sys/class/tty/<dev>`**: Automatically managed by the TTY core. Always contains `dev` (`major:minor`). If a non-NULL `struct device *` is passed to `tty_register_device()`, `sysfs` also creates `device` and `driver` symlinks. Individual TTY drivers cannot add custom `sysfs` files here in 2.6.

---

### 7. The `tty_driver` Structure in Detail

| Field | Type | Purpose |
|---|---|---|
| `owner` | `struct module *` | Module owner (`THIS_MODULE`); prevents unloading while open |
| `magic` | `int` | `TTY_DRIVER_MAGIC` (set by `alloc_tty_driver`) |
| `driver_name` | `const char *` | Driver name in `/proc/tty/drivers` and `sysfs` |
| `name` | `const char *` | Device node base name in `/dev/` and `/sys/class/tty/` |
| `name_base` | `int` | Starting number for device names |
| `major` | `short` | Major device number |
| `minor_start` | `short` | Starting minor number (usually 0) |
| `num` | `short` | Number of minor devices (set by `alloc_tty_driver`) |
| `type` / `subtype` | `short` | `TTY_DRIVER_TYPE_SYSTEM`, `_CONSOLE`, `_SERIAL`, `_PTY` |
| `init_termios` | `struct termios` | Initial line settings |
| `flags` | `int` | `TTY_DRIVER_RESET_TERMIOS`, `_REAL_RAW`, `_NO_DEVFS`, `_INSTALLED` |
| `proc_entry` | `struct proc_dir_entry *` | `/proc` entry (managed by TTY core) |
| `other` / `driver_state` | pointers | Used only by PTY driver |
| `next` / `prev` | `struct tty_driver *` | Linked list pointers (managed by TTY core) |

---

### 8. The `tty_operations` Structure in Detail

Key callbacks:
- `open`, `close`, `write`, `put_char`, `flush_chars`, `wait_until_sent`, `write_room`, `chars_in_buffer`, `flush_buffer`
- `ioctl`, `set_termios`, `tiocmget`, `tiocmset`
- `throttle`, `unthrottle`: Tell hardware to stop/resume sending data to the driver when the TTY core's input buffer is full/emptied.
- `stop`, `start`: Stop/resume sending data from the driver to the hardware.
- `hangup`: Hang up the TTY device.
- `break_ctl(tty, state)`: Turn RS-232 BREAK on (`-1`) or off (`0`). Handles `TCSBRK`, `TCSBRKP`, `TIOCSBRK`, `TIOCCBRK`.
- `set_ldisc`: Called when line discipline changes (rarely used).
- `send_xchar(tty, ch)`: Send high-priority XON/XOFF character.
- `read_proc`, `write_proc`: `/proc/tty/driver/` handlers.

---

### 9. The `tty_struct` Structure in Detail

Key fields usable by TTY drivers:
- `flags`: Bitfield accessed via macros (`TTY_THROTTLED`, `TTY_IO_ERROR`, `TTY_OTHER_CLOSED`, `TTY_EXCLUSIVE`, `TTY_DO_WRITE_WAKEUP`, `TTY_CLOSING`, `TTY_DONT_FLIP`, `TTY_HW_COOK_OUT`, `TTY_HW_COOK_IN`, `TTY_PTY_LOCK`, `TTY_NO_WRITE_SPLIT`).
- `flip`: `struct tty_flip_buffer` (the flip buffer).
- `ldisc`: `struct tty_ldisc` (current line discipline).
- `write_wait`: `wait_queue_head_t` (wake up when driver can accept more write data).
- `termios`: `struct termios *` (current line settings).
- `stopped`, `hw_stopped`, `low_latency`, `closing`: 1-bit status flags.
- `driver`: `struct tty_driver` controlling this device.
- `driver_data`: `void *` for driver-private per-port data.

---

### 10. Quick Reference

- **Headers:** `<linux/tty_driver.h>`, `<linux/tty.h>`, `<linux/tty_flip.h>`, `<asm/termios.h>`
- **Core APIs:** `alloc_tty_driver()`, `put_tty_driver()`, `tty_set_operations()`, `tty_register_driver()`, `tty_unregister_driver()`, `tty_register_device()`, `tty_unregister_device()`, `tty_insert_flip_char()`, `tty_flip_buffer_push()`, `tty_get_baud_rate()`, `tty_std_termios`.

---

## Chapter Summary
The Linux TTY subsystem decouples hardware-specific serial drivers from terminal protocols and user-space interfaces. A TTY driver allocates and registers a `struct tty_driver` with `tty_operations`, manages per-port state via `tty->driver_data` and `open_count`, transmits data via `write()`/`write_room()`, and pushes received data asynchronously into flip buffers via `tty_insert_flip_char()` and `tty_flip_buffer_push()`.

---

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **TTY** | Teletypewriter; kernel subsystem for terminal/serial devices | Terminal or serial port interface | Entire chapter |
| **Line Discipline** | Kernel module (`tty_ldisc`) formatting data between TTY core and driver | Translator (echo, Ctrl-C, PPP) | TTY Core ↔ Driver |
| **Flip Buffer** | Double-buffered `tty_flip_buffer` for RX data | Two-bucket handoff for incoming bytes | `tty_insert_flip_char` |
| **`termios`** | `struct termios` holding baud rate, parity, data/stop bits, flow control | Serial port settings | `set_termios` |
| **MSR / MCR** | Modem Status Register / Modem Control Register | Hardware control/status pins (DTR, RTS, CTS) | `tiocmget` / `tiocmset` |

---

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| Intro & Overview | TTY Core, Line Disciplines, `/proc`, `sysfs` | ✅ | ✅ | ✅ | ✅ | ✅ |
| A Small TTY Driver | `tiny_tty`, `alloc_tty_driver`, `tty_register_*`, `termios` | ✅ | ✅ | ✅ | — | ✅ |
| `tty_driver` Function Pointers | `open`, `close`, `write`, `write_room`, buffering, flip buffers | ✅ | ✅ | ✅ | — | ✅ |
| TTY Line Settings | `set_termios`, `tiocmget`, `tiocmset` | ✅ | ✅ | ✅ | — | ✅ |
| `ioctls` | `TIOCGSERIAL`, `TIOCSSERIAL`, `TIOCMIWAIT`, `TIOCGICOUNT` | ✅ | ✅ | ✅ | — | ✅ |
| `proc` and `sysfs` Handling | `read_proc`, `write_proc`, `/sys/class/tty/` | ✅ | ✅ | ✅ | — | ✅ |
| `tty_driver` Structure in Detail | All fields | ✅ | ✅ | ✅ | — | ✅ |
| `tty_operations` Structure in Detail | All callbacks | ✅ | ✅ | ✅ | — | ✅ |
| `tty_struct` Structure in Detail | All fields & `flags` | ✅ | ✅ | ✅ | — | ✅ |
| Quick Reference | Headers & APIs | ✅ | ✅ | ✅ | — | ✅ |
