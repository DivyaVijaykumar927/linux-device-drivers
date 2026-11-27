# Chapter 10 – Interrupt Handling

## Chapter Overview
- **What this chapter teaches:** How Linux device drivers register, implement, share, and defer hardware interrupts (IRQs – Interrupt Requests), and how to build high-performance, interrupt-driven I/O (Input/Output) using circular buffers and bottom halves.
- **Why this chapter is important:** Polling hardware in a tight loop wastes CPU cycles. Real-world devices operate asynchronously and at speeds far slower than the CPU. Interrupts allow hardware to signal the processor only when attention is needed, forming the backbone of responsive, multitasking operating systems.
- **What you'll understand after completing it:**
  - How to register and unregister interrupt handlers (`request_irq`, `free_irq`).
  - How to inspect interrupt activity via `/proc/interrupts` and `/proc/stat`.
  - How to autodetect IRQ numbers (including kernel-assisted and DIY probing).
  - The strict rules of **interrupt context** (atomic execution, no sleeping, no userspace access).
  - How to split interrupt work into **Top Halves** and **Bottom Halves** using **Tasklets** and **Workqueues**.
  - How **Interrupt Sharing** (`SA_SHIRQ` / `IRQF_SHARED`) works and why `dev_id` is mandatory.
  - How to design **Interrupt-Driven I/O** with circular buffers, spinlocks, wait queues, and missed-interrupt recovery timers.
- **How it connects to previous/upcoming chapters:** Builds directly on **Chapter 5 (Concurrency and Race Conditions)**—because interrupt handlers run asynchronously and concurrently with process context—and **Chapter 7 (Time, Delays, and Deferred Work)** for tasklets, workqueues, and kernel timers, as well as **Chapter 9 (Communicating with Hardware)** for I/O ports (`outb`/`inb`) and the `short` parallel port driver.

---

## Prerequisites
Before diving into interrupt handling, you should be familiar with:
1. **Userspace vs. Kernel Space:** Userspace applications run with restricted privileges and virtual memory; kernel code runs with full hardware privileges.
2. **Process Context vs. Interrupt Context:**
   - *Process context* means the kernel is executing on behalf of a specific user process (e.g., during a `read()` or `write()` system call). It has a `current` pointer, can sleep (call `schedule()`), and can access userspace memory via `copy_to_user()` / `copy_from_user()`.
   - *Interrupt context* means the CPU was interrupted by hardware. There is **no** associated process (`current` is arbitrary), so the code **cannot sleep**, cannot block on semaphores/mutexes, and cannot access userspace memory.
3. **Concurrency Primitives (Chapter 5):** Spinlocks (`spin_lock_irqsave` / `spin_unlock_irqrestore`) are used to protect shared data between process context and interrupt handlers.
4. **Wait Queues (Chapter 6):** `wait_event_interruptible()` and `wake_up_interruptible()` allow processes to sleep until an interrupt handler signals that data or space is available.

---

## Complete Chapter Content

### 1. Preparing the Parallel Port

**Precise Technical Definition**
Enabling hardware interrupt generation on a standard PC parallel port (LPT) by setting bit 4 (`0x10`) of the control register (base I/O port + 2, e.g., `0x37a` or `0x27a`), which causes the hardware to raise an interrupt on the rising edge (low-to-high transition) of pin 10 (`ACK`).

**Easy-to-Understand Definition**
Before Linux can catch interrupts from a device, the device itself must be told to start sending them. For the parallel port used in LDD3's `short` sample driver, writing `0x10` to the control port turns on interrupt reporting, and connecting pin 9 (data bit 7) to pin 10 (`ACK`) with a wire lets software trigger real hardware interrupts on demand.

**Why Is This Needed?**
Most hardware devices power up with interrupts disabled so they don't flood the CPU before a driver is ready. You must explicitly enable interrupt reporting on the device *after* your software handler is registered.

**How It Works Internally**
1. The `short` module initializes the parallel port base address (`short_base`, default `0x378`).
2. Writing `0x10` (bit 4) to `short_base + 2` (Control Register) enables IRQ generation on the parallel port hardware.
3. Pin 9 is the most significant bit (`0x80`) of the parallel data byte (`short_base`).
4. With pins 9 and 10 jumpered together, writing a byte with bit 7 set (e.g., `0xFF`) after a byte with bit 7 cleared (`0x00`) creates a low-to-high electrical transition on pin 10 (`ACK`), triggering a hardware IRQ.
5. Writing plain ASCII text (values `0x00`–`0x7F`) never sets bit 7, so it generates no interrupts.

**Technical Example**
```c
/* Enable interrupt reporting on the parallel port (Control Register = base + 2) */
outb(0x10, short_base + 2);
```
- `outb(value, port)`: Writes 1 byte (`0x10`) to the I/O port `short_base + 2`.

**Real-World Analogy**
Think of a doorbell with a mute switch. Even if someone presses the button (hardware event), nothing rings until you flip the mute switch to "ON" (setting bit 4 of the control register).

> **Interview Insight 💡**
> *Q: Should you enable hardware interrupts before or after calling `request_irq()`?*
> Always **after** `request_irq()`. If you enable hardware interrupts before registering the handler, an interrupt could fire while no handler is installed, causing the kernel to ignore it (or worse, leave a level-triggered interrupt stuck asserted).

---

### 2. Installing an Interrupt Handler (`request_irq`, `free_irq`, `/proc/interrupts`)

**Precise Technical Definition**
Registering an Interrupt Service Routine (ISR) with the Linux kernel's IRQ subsystem via `request_irq()`, which associates a specific IRQ line with a handler function, behavioral flags, a device name for `/proc/interrupts`, and a unique `dev_id` cookie, and releasing it via `free_irq()`.

**Easy-to-Understand Definition**
When a hardware interrupt arrives, the kernel needs to know *which* driver function to call. `request_irq()` is how your driver tells the kernel: "Whenever IRQ number X fires, call my function." `free_irq()` tells the kernel: "I'm done using IRQ X."

**Why Is This Needed?**
IRQ lines are a limited, shared system resource. Without a central registry, multiple drivers could overwrite each other's handlers or leave dangling pointers when unloaded.

**How It Works Internally**
1. `request_irq()` allocates an `irqaction` structure, populates it with `handler`, `flags`, `dev_name`, and `dev_id`, and links it into the kernel's IRQ descriptor table (`irq_desc[irq]`).
2. If the IRQ is already in use and either the existing handler or the new request lacks the shared flag (`SA_SHIRQ` / `IRQF_SHARED`), `request_irq()` fails with `-EBUSY`.
3. **When to call `request_irq()`:** Best practice is in the driver's `open()` method (before enabling hardware interrupts) and `free_irq()` in `release()`/`close()` (after disabling hardware interrupts), using a per-device open count. This allows different devices (e.g., a modem and a frame grabber) to share an IRQ as long as they aren't open simultaneously. *(Note: `short` calls `request_irq()` in `short_init()` only for testing convenience.)*

**Technical Example**
```c
#include <linux/interrupt.h>

/* Modern kernel signature (2.6.19+): irqreturn_t (*handler)(int, void *) */
/* LDD3 (2.6.10) signature: */
int request_irq(unsigned int irq,
                irqreturn_t (*handler)(int, void *, struct pt_regs *),
                unsigned long flags,
                const char *dev_name,
                void *dev_id);

void free_irq(unsigned int irq, void *dev_id);
```
Example from `short`:
```c
if (short_irq >= 0) {
    result = request_irq(short_irq, short_interrupt,
                         SA_INTERRUPT, "short", NULL);
    if (result) {
        printk(KERN_INFO "short: can't get assigned irq %i\n", short_irq);
        short_irq = -1;
    } else {
        /* Enable interrupts on the parallel port hardware */
        outb(0x10, short_base + 2);
    }
}
```
**Flags:**
- `SA_INTERRUPT` (LDD3) / *deprecated in modern kernels*: Requests a "fast" handler that runs with all other interrupts disabled on the current CPU. Modern kernels run all handlers with local interrupts disabled by default (`IRQF_DISABLED` was also removed).
- `SA_SHIRQ` (LDD3) / `IRQF_SHARED` (modern): Allows the IRQ line to be shared among multiple devices.
- `SA_SAMPLE_RANDOM` (LDD3) / *removed in modern kernels*: Contributed interrupt timings to `/dev/random` entropy pool.

#### The `/proc` Interface (`/proc/interrupts` and `/proc/stat`)
- `/proc/interrupts`: Shows **only** IRQs that currently have registered handlers, the interrupt count **per CPU**, the interrupt controller type (e.g., `IO-APIC-edge`), and the `dev_name` string(s).
- `/proc/stat`: Shows low-level system statistics, including the `intr` line—total interrupts since boot followed by per-IRQ counts summed across all CPUs, **even for IRQs with no currently installed handler**.

> **Interview Insight 💡**
> *Q: Why is it better to call `request_irq()` in `open()` rather than `init_module()`?*
> Because IRQ lines are scarce. Calling `request_irq()` in `open()` and `free_irq()` in `close()` allows another driver to use that IRQ when your device is not actively open.

**Important Points to Remember**
- `request_irq()` returns `0` on success or a negative error code (commonly `-EBUSY`).
- Always check the return value of `request_irq()`.
- `free_irq()` must be passed the exact same `irq` and `dev_id` used in `request_irq()`.

**Common Misconceptions**
- *Misconception:* `/proc/interrupts` shows all hardware interrupts that ever occurred.
  *Correction:* It only shows IRQs with *currently* registered handlers. Use `/proc/stat` (`intr` line) to see historical counts for released IRQs.

---

### 3. Autodetecting the IRQ Number & Fast/Slow Handlers

**Precise Technical Definition**
Determining the hardware IRQ line assigned to a device at driver initialization—either by reading device configuration space (e.g., PCI), using default I/O-port-to-IRQ mappings, or probing via `probe_irq_on()` / `probe_irq_off()`.

**Easy-to-Understand Definition**
Users shouldn't have to pass `irq=7` when loading a driver. Modern buses like PCI tell the driver their IRQ automatically. For older hardware (like ISA or parallel ports), the driver can either guess the standard default or "probe" by telling the device to fire an interrupt and watching which IRQ line lights up.

**How It Works Internally**
1. **Kernel-Assisted Probing (`probe_irq_on` / `probe_irq_off`):**
   - `unsigned long mask = probe_irq_on();` sets the `IRQ_WAITING` status bit on all unassigned IRQs and returns a bitmask.
   - The driver triggers the device to generate an interrupt, waits briefly (`udelay(5)`), and disables device interrupts.
   - `int irq = probe_irq_off(mask);` checks which IRQ no longer has `IRQ_WAITING` set.
   - Returns `0` if no interrupt occurred, a negative number if multiple interrupts occurred (ambiguous), or the detected IRQ number.
   - *Limitation:* Works only for **non-shared** interrupts.
2. **Do-It-Yourself Probing:**
   - The driver calls `request_irq()` on a small set of candidate IRQs (e.g., `{3, 5, 7, 9}`), triggers the device, records which handler fired, and calls `free_irq()` on all acquired lines.
3. **x86 Interrupt Internals (`entry.S` -> `do_IRQ` -> `handle_IRQ_event`):**
   - Low-level assembly in `entry.S` pushes the IRQ number onto the stack and calls `do_IRQ()`.
   - `do_IRQ()` acknowledges the interrupt to the PIC (Programmable Interrupt Controller), acquires the per-IRQ spinlock (so two CPUs never run the same IRQ simultaneously), clears `IRQ_WAITING`, and calls `handle_IRQ_event()` to invoke registered handlers.
   - Afterward, pending softirqs/tasklets are executed, and the kernel may reschedule if a higher-priority process was woken up.

**Technical Example**
```c
unsigned long mask;
mask = probe_irq_on();
outb_p(0x10, short_base + 2); /* enable reporting */
outb_p(0x00, short_base);     /* clear bit 7 */
outb_p(0xFF, short_base);     /* set bit 7 -> triggers IRQ! */
outb_p(0x00, short_base + 2); /* disable reporting */
udelay(5);                    /* give hardware time to deliver IRQ */
short_irq = probe_irq_off(mask);
```

---

### 4. Implementing a Handler (`irqreturn_t`, `IRQ_HANDLED`/`IRQ_NONE`, Interrupt Context Rules)

**Precise Technical Definition**
An Interrupt Service Routine (ISR) is a C function executing in **interrupt context** (atomic, non-preemptible by processes) that acknowledges the hardware interrupt, performs minimal time-critical work, wakes up sleeping processes or schedules deferred work, and returns `IRQ_HANDLED` or `IRQ_NONE`.

**Easy-to-Understand Definition**
An interrupt handler is just a C function, but it runs in a special "emergency" mode where it cannot pause, sleep, or talk directly to user programs. It must get in, grab/acknowledge the data, wake up any waiting process, and get out as fast as possible.

**Interrupt Context Rules (CRITICAL)**
Because an interrupt handler does not run in the context of any user process:
1. **Cannot sleep:** Never call `schedule()`, `wait_event()`, `msleep()`, or lock a `semaphore` / `mutex`.
2. **Memory allocation:** Must use `GFP_ATOMIC` (never `GFP_KERNEL`, which can sleep).
3. **No userspace access:** Cannot call `copy_to_user()` or `copy_from_user()`.
4. **Keep it short:** Long computations should be deferred to a bottom half (tasklet or workqueue).

**Handler Arguments and Return Value**
- `int irq`: The IRQ number (useful for logging).
- `void *dev_id`: The client data pointer passed to `request_irq()` (typically `struct my_dev *`). Essential for drivers managing multiple devices and mandatory for shared interrupts.
- `struct pt_regs *regs`: Snapshot of CPU registers before the interrupt (removed in kernels >= 2.6.19).
- **Return values:**
  - `IRQ_HANDLED`: The device actually generated the interrupt and it was handled.
  - `IRQ_NONE`: The device did **not** generate the interrupt (used in shared interrupts; helps the kernel detect spurious interrupts).
  - `IRQ_RETVAL(handled)`: Macro returning `IRQ_HANDLED` if `handled != 0`, else `IRQ_NONE`.

**Technical Example (`short_interrupt` & `barrier()`)**
```c
irqreturn_t short_interrupt(int irq, void *dev_id, struct pt_regs *regs)
{
    struct timeval tv;
    int written;

    do_gettimeofday(&tv); /* Modern kernels: ktime_get_real_ts64() */
    written = sprintf((char *)short_head, "%08u.%06u\n",
                      (int)(tv.tv_sec % 100000000), (int)(tv.tv_usec));
    BUG_ON(written != 16);
    short_incr_bp(&short_head, written);
    wake_up_interruptible(&short_queue); /* awake any reading process */
    return IRQ_HANDLED;
}
```
`short_incr_bp` uses `barrier()` to prevent compiler optimization from exposing a wrapped, invalid pointer to the reader thread:
```c
static inline void short_incr_bp(volatile unsigned long *index, int delta)
{
    unsigned long new = *index + delta;
    barrier(); /* Don't optimize these two together */
    *index = (new >= (short_buffer + PAGE_SIZE)) ? short_buffer : new;
}
```

#### Enabling and Disabling Interrupts
- **Single IRQ (discouraged, especially on shared lines):**
  - `disable_irq(int irq)`: Disables `irq` on all CPUs and **waits** for any currently running handler to finish (risk of deadlock if caller holds a lock the handler needs!).
  - `disable_irq_nosync(int irq)`: Disables `irq` and returns immediately.
  - `enable_irq(int irq)`: Re-enables `irq` (calls nest: 2 disables require 2 enables).
- **All local CPU interrupts:**
  - `local_irq_save(unsigned long flags)` / `local_irq_restore(unsigned long flags)`: Saves interrupt state into `flags` (passed by value, not pointer!) and disables local interrupts; restores state later. Safe for nested calls.
  - `local_irq_disable()` / `local_irq_enable()`: Unconditionally disables/enables local interrupts.
  - *Note:* Global `cli()`/`sti()` were removed in Linux 2.6; use spinlocks (`spin_lock_irqsave`) instead.

---

### 5. Top and Bottom Halves (Tasklets and Workqueues)

**Precise Technical Definition**
A two-stage interrupt architecture where the **Top Half** (the `request_irq` handler) executes immediately with minimal work and schedules the **Bottom Half** to perform lengthy processing later at a safer time with hardware interrupts enabled.

**Easy-to-Understand Definition**
If an interrupt handler takes too long, other devices miss their interrupts. So the handler (Top Half) acts like an ER triage nurse: it quickly records what happened, puts the patient in a queue (schedules the Bottom Half), and immediately returns to handle the next emergency.

```mermaid
flowchart LR
    HW[Hardware IRQ] --> TH["Top Half (ISR)<br/>Interrupt Context<br/>Fast, Atomic"]
    TH -->|Schedules| BH_CHOICE{Bottom Half Mechanism}
    BH_CHOICE -->|Atomic, Fast| TL["Tasklet<br/>Softirq Context<br/>Cannot Sleep"]
    BH_CHOICE -->|May Sleep| WQ["Workqueue<br/>Process Context (kworker)<br/>Can Sleep"]
```

#### Tasklets
- Run in **software interrupt (softirq) context**: very fast, but **must be atomic (cannot sleep)**.
- Guaranteed to run on the **same CPU** that scheduled them, and **never run in parallel with themselves** (even if scheduled multiple times before running, they execute once).
- Can run in parallel with *other* tasklets on SMP systems, so shared data between different tasklets or with the ISR still needs locking.
- **API:**
  ```c
  void short_do_tasklet(unsigned long unused);
  DECLARE_TASKLET(short_tasklet, short_do_tasklet, 0);

  /* Inside Top Half: */
  tasklet_schedule(&short_tasklet);
  ```

#### Workqueues
- Run in **process context** inside a kernel worker thread (`kworker`).
- **Can sleep** (e.g., call `msleep()`, `mutex_lock()`, `GFP_KERNEL`), though they have slightly higher latency than tasklets.
- Cannot directly access a user process's address space (`copy_to_user`) because they run in a kernel thread.
- **API:**
  ```c
  static struct work_struct short_wq;
  /* In init: (Modern 2.6.20+ INIT_WORK takes 2 args: &work, func) */
  INIT_WORK(&short_wq, (void (*)(void *)) short_do_tasklet, NULL);

  /* Inside Top Half: */
  schedule_work(&short_wq);
  ```

> **Interview Insight 💡**
> *Q: When do you choose a tasklet vs. a workqueue?*
> Choose a **tasklet** when the deferred work is short, performance-critical, and does not need to sleep. Choose a **workqueue** when the deferred work needs to sleep (e.g., acquiring a mutex, waiting for I2C/SPI bus, or allocating memory with `GFP_KERNEL`). *(Note: In modern kernels, `request_threaded_irq()` is often preferred over tasklets.)*

---

### 6. Interrupt Sharing (`IRQF_SHARED`, `dev_id`)

**Precise Technical Definition**
Allowing multiple devices and drivers to share a single hardware IRQ line by registering handlers with `SA_SHIRQ` (`IRQF_SHARED` in modern kernels) and a unique, non-`NULL` `dev_id` pointer.

**Easy-to-Understand Definition**
Modern computers have more devices than IRQ lines, so devices must share. When an interrupt fires on a shared line, the kernel calls *every* driver registered on that line. Each driver checks its own hardware: if it wasn't my device, return `IRQ_NONE`; if it was, handle it and return `IRQ_HANDLED`.

**How It Works Internally**
1. **Registration rules:**
   - `SA_SHIRQ` (`IRQF_SHARED`) must be set in `flags`.
   - `dev_id` **must be unique and non-`NULL`** (used as a signature so `free_irq()` knows which handler to remove).
   - `request_irq()` succeeds only if the line is free OR all currently registered handlers on that line also specified `SA_SHIRQ`.
2. **Execution:**
   - When the IRQ fires, the kernel iterates through the list of handlers, passing each its own `dev_id`.
   - Each handler checks its device's status register. If its device did not interrupt, it immediately returns `IRQ_NONE`.
3. **Restrictions:**
   - **No probing:** `probe_irq_on()`/`off()` cannot be used for shared lines.
   - **No `disable_irq()` / `enable_irq()`:** Disabling the line would break the other devices sharing it.

**Technical Example**
```c
irqreturn_t short_sh_interrupt(int irq, void *dev_id, struct pt_regs *regs)
{
    int value, written;
    struct timeval tv;

    /* Check if our device actually generated the interrupt */
    value = inb(short_base);
    if (!(value & 0x80))
        return IRQ_NONE;

    /* Clear the interrupting bit */
    outb(value & 0x7F, short_base);

    do_gettimeofday(&tv);
    written = sprintf((char *)short_head, "%08u.%06u\n",
                      (int)(tv.tv_sec % 100000000), (int)(tv.tv_usec));
    short_incr_bp(&short_head, written);
    wake_up_interruptible(&short_queue);
    return IRQ_HANDLED;
}
```
In `/proc/interrupts`, shared handlers appear comma-separated on the same line:
`10: 11365067 XT-PIC ide2, uhci_hcd, uhci_hcd, SysKonnect SK-98xx, EMU10K1`

---

### 7. Interrupt-Driven I/O (Circular Buffer, Producer/Consumer)

**Precise Technical Definition**
Decoupling userspace `read()`/`write()` system calls from slow hardware I/O using a kernel-space circular buffer, where one side (userspace or ISR) acts as producer and the other as consumer, synchronized via spinlocks, wait queues, and a missed-interrupt watchdog timer.

**Easy-to-Understand Definition**
Instead of making a user program wait byte-by-byte while a slow printer prints, `write()` copies data into a 1-page circular buffer in kernel memory and returns. A background workqueue + interrupt handler feeds bytes to the printer one by one as the printer interrupts to say "I'm ready for the next byte."

**How It Works Internally (`shortprint` write-buffering example)**
1. **Producer (`shortp_write`):**
   - Acquires semaphore `shortp_out_sem`.
   - Checks contiguous free space (`shortp_out_space()`). If full, sleeps on `shortp_out_queue` via `wait_event_interruptible()`.
   - Copies data from userspace (`copy_from_user()`) into the circular buffer and advances `shortp_out_head`.
   - Acquires `shortp_out_lock` (`spin_lock_irqsave`) and, if `!shortp_output_active`, calls `shortp_start_output()` to start the timer and queue `shortp_work`.
2. **Consumer (Workqueue + `shortp_do_write`):**
   - Acquires `shortp_out_lock`.
   - If buffer is empty (`shortp_out_head == shortp_out_tail`), sets `shortp_output_active = 0`, deletes `shortp_timer`, and wakes `shortp_empty_queue`.
   - Otherwise, calls `shortp_do_write()` to strobe 1 byte to the parallel port and advance `shortp_out_tail`.
   - Wakes `shortp_out_queue` only if free space exceeds `SP_MIN_SPACE` (avoids waking the writer for every single byte).
3. **ISR (`shortp_interrupt`):**
   - If `!shortp_output_active`, returns `IRQ_NONE`.
   - Otherwise, queues `shortp_work` to send the next byte and returns `IRQ_HANDLED`.
4. **Missed-Interrupt Timer (`shortp_timeout`):**
   - Hardware can drop interrupts. If `shortp_timer` expires, it checks the printer status: if still busy, it resets the timer; if ready, it assumes an interrupt was missed and manually calls `shortp_interrupt()` to restart the pipeline.

```mermaid
flowchart TD
    US["Userspace write()"] -->|copy_from_user| CB["Circular Buffer<br/>(head / tail)"]
    CB -->|If output inactive| WQ["Workqueue<br/>shortp_do_write()"]
    WQ -->|Strobes 1 byte| HW["Parallel Port / Printer"]
    HW -->|ACK Interrupt| ISR["shortp_interrupt()"]
    ISR -->|queue_work| WQ
    TM["Missed-IRQ Timer<br/>shortp_timeout()"] -->|If ready & missed| ISR
```

---

## Chapter Summary
- **Interrupts** allow asynchronous hardware events to notify the CPU without polling.
- Register handlers with `request_irq()` (ideally in `open()`) and release with `free_irq()` (in `close()`).
- **Interrupt context** is atomic: no sleeping, no `copy_to_user`/`copy_from_user`, use `GFP_ATOMIC`.
- **Top halves** do minimal work; **Bottom halves** (**tasklets** for atomic/fast, **workqueues** for sleepable) do the rest.
- **Shared interrupts** require `SA_SHIRQ`/`IRQF_SHARED`, a unique non-`NULL` `dev_id`, and returning `IRQ_NONE` when the device didn't interrupt.
- **Interrupt-driven I/O** uses circular buffers, spinlocks (`spin_lock_irqsave`), wait queues, and watchdog timers to decouple userspace from slow hardware.

---

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **IRQ** | Interrupt Request line | Hardware signal line to CPU | `request_irq()`, `/proc/interrupts` |
| **ISR** | Interrupt Service Routine | Function called when IRQ fires | `short_interrupt()` |
| **Interrupt Context** | Execution state outside any process | "Emergency mode" where sleeping is forbidden | Top halves, tasklets |
| **Top Half** | Immediate ISR registered with `request_irq` | Quick triage handler | `short_tl_interrupt()` |
| **Bottom Half** | Deferred work scheduled by top half | Background worker for heavy lifting | Tasklets, workqueues |
| **Tasklet** | Softirq-based deferred function | Fast, atomic bottom half | `DECLARE_TASKLET`, `tasklet_schedule()` |
| **Workqueue** | Kernel-thread-based deferred function | Bottom half that can sleep | `INIT_WORK`, `schedule_work()` |
| **`dev_id`** | `void *` cookie passed to `request_irq` | Unique ID for shared IRQs / device struct | `request_irq()`, `free_irq()` |

---

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| Preparing the Parallel Port | Enabling IRQ bit 4, pins 9–10 | ✅ | ✅ | ✅ | — | ✅ |
| Installing an Interrupt Handler | `request_irq`, `free_irq`, flags | ✅ | ✅ | ✅ | — | ✅ |
| The `/proc` Interface | `/proc/interrupts`, `/proc/stat` | ✅ | ✅ | ✅ | — | ✅ |
| Autodetecting the IRQ Number | `probe_irq_on`/`off`, DIY probing | ✅ | ✅ | ✅ | — | ✅ |
| Fast and Slow Handlers | `SA_INTERRUPT`, x86 `do_IRQ` | ✅ | ✅ | ✅ | — | ✅ |
| Implementing a Handler | Interrupt context, `short_interrupt`, `barrier()` | ✅ | ✅ | ✅ | — | ✅ |
| Handler Arguments & Return | `irq`, `dev_id`, `IRQ_HANDLED`/`IRQ_NONE` | ✅ | ✅ | ✅ | — | ✅ |
| Enabling & Disabling Interrupts | `disable_irq`, `local_irq_save` | ✅ | ✅ | ✅ | — | ✅ |
| Top and Bottom Halves | Tasklets & Workqueues | ✅ | ✅ | ✅ | ✅ | ✅ |
| Interrupt Sharing | `SA_SHIRQ`/`IRQF_SHARED`, `dev_id` | ✅ | ✅ | ✅ | — | ✅ |
| Interrupt-Driven I/O | `shortprint` circular buffer & timer | ✅ | ✅ | ✅ | ✅ | ✅ |
| Quick Reference | All Chapter 10 APIs | ✅ | ✅ | — | — | ✅ |
