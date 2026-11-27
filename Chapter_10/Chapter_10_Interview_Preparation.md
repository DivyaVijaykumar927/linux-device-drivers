# Chapter 10 Interview Preparation — Interrupt Handling

## Beginner Questions (with detailed answers)

**1. What is an interrupt, and why do device drivers use them instead of polling?**
An interrupt is an asynchronous hardware signal sent to the CPU by a peripheral device when it needs attention (e.g., data arrived, transfer complete). Polling wastes CPU cycles in a tight loop checking device status; interrupts allow the CPU to execute other processes and only service the device when an event actually occurs.

**2. What are `request_irq()` and `free_irq()`, and when should a driver call them?**
`request_irq()` registers an Interrupt Service Routine (ISR) for a specific IRQ line, and `free_irq()` unregisters it. Best practice is to call `request_irq()` in the driver's `open()` method (before enabling hardware interrupts) and `free_irq()` in `release()`/`close()` (after disabling hardware interrupts), using a per-device open count. This conserves scarce IRQ lines so unused devices don't hold them.

**3. What is the difference between `/proc/interrupts` and `/proc/stat`?**
- `/proc/interrupts` displays **only** IRQs that currently have registered handlers, along with per-CPU counts, PIC type, and `dev_name`.
- `/proc/stat` (the `intr` line) displays total interrupts since boot and per-IRQ counts summed across all CPUs, **including** IRQs whose handlers have since been released.

**4. What are the strict rules of interrupt context?**
Because an ISR does not run in the context of any user process:
1. It **cannot sleep** (no `schedule()`, `msleep()`, `wait_event()`, `mutex_lock()`, or `down()`).
2. It **cannot access userspace memory** (no `copy_to_user()` or `copy_from_user()`).
3. Any dynamic memory allocation must use `GFP_ATOMIC` (never `GFP_KERNEL`).
4. It must execute as quickly as possible.

---

## Intermediate Questions (with detailed answers)

**5. Explain the Top Half vs. Bottom Half architecture.**
Hardware interrupts must be serviced quickly so other devices aren't delayed, yet some interrupt responses require significant work. Linux splits handling into:
- **Top Half:** The ISR registered with `request_irq()`. It runs in interrupt context, acknowledges the hardware, copies/saves minimal data, schedules the bottom half, and exits immediately.
- **Bottom Half:** Deferred work executed later with hardware interrupts enabled. Implemented via **tasklets** (softirq context, fast, atomic, cannot sleep) or **workqueues** (process context in `kworker`, can sleep).

**6. Compare Tasklets and Workqueues.**
| Feature | Tasklet | Workqueue |
|---|---|---|
| **Execution Context** | Softirq (atomic) | Process context (`kworker`) |
| **Can Sleep?** | **No** | **Yes** |
| **CPU Affinity** | Runs on same CPU that scheduled it | May run on any CPU (unless bound) |
| **Concurrency** | Never runs in parallel with itself | Can run concurrently if queued on different CPUs |
| **Use Case** | Fast, non-blocking post-processing | Work needing mutexes, `msleep()`, `GFP_KERNEL` |

**7. How does Interrupt Sharing work in Linux? What are its requirements?**
Multiple devices can share an IRQ line if:
1. Every handler on that line is registered with `SA_SHIRQ` (`IRQF_SHARED` in modern kernels).
2. Every handler passes a **unique, non-`NULL` `dev_id`** pointer (used by `free_irq()` to identify which handler to remove, and by the ISR to identify its device).
3. Each handler checks its own hardware status register on entry and immediately returns `IRQ_NONE` if its device did not generate the interrupt, or `IRQ_HANDLED` if it did.
4. Shared handlers **must not** call `disable_irq()` or `enable_irq()`, as that would affect other devices on the same line.

---

## Advanced Questions (with detailed answers)

**8. Why can `disable_irq()` cause a deadlock, and how does `disable_irq_nosync()` differ?**
`disable_irq(irq)` disables the IRQ across all CPUs and **waits** for any currently executing handler for that IRQ to finish. If the caller holds a spinlock that the running ISR is trying to acquire, the caller waits for the ISR to finish while the ISR waits for the spinlock—causing a **deadlock**. `disable_irq_nosync(irq)` disables the IRQ and returns immediately without waiting, avoiding the deadlock but requiring care against race conditions.

**9. How does `short_incr_bp()` safely update a circular buffer pointer without locks, and why is `barrier()` needed?**
```c
unsigned long new = *index + delta;
barrier();
*index = (new >= (short_buffer + PAGE_SIZE)) ? short_buffer : new;
```
Without `barrier()`, the compiler could optimize away `new` and write `*index += delta` first, then check if it wrapped. For a brief moment, `*index` would hold an out-of-bounds address, which a concurrent reader/writer could observe. `barrier()` forces the compiler to compute `new` completely before updating `*index` atomically in a single store.

**10. What happens if a hardware device drops an interrupt in an interrupt-driven I/O driver?**
If the driver relies solely on interrupts to advance a state machine (like `shortprint` sending the next byte), a missed interrupt will stall I/O forever. The solution is a **watchdog kernel timer** (`shortp_timer`) armed whenever output starts and reset on each byte. If the timer expires, the handler checks hardware status: if the device is still busy, it re-arms the timer; if the device is ready, it assumes an interrupt was missed and manually invokes the ISR to restart the pipeline.

---

## Scenario-Based Questions (with detailed answers)

**11. You are writing a driver for an I2C sensor that asserts an IRQ when data is ready. Reading the sensor over I2C can sleep. How do you design the interrupt handling?**
Because I2C transfers can sleep, you **cannot** read the sensor inside the Top Half ISR or inside a Tasklet.
- **Solution:** Use a **Workqueue** (or `request_threaded_irq()` in modern kernels). The Top Half ISR simply acknowledges/disables the sensor's IRQ if needed and calls `schedule_work(&sensor_work)`. The workqueue function runs in `kworker` process context, performs the sleeping I2C read, stores the data, and wakes up any waiting userspace reader.

**12. Your driver's `probe_irq_off()` consistently returns a negative number. What does this mean and how do you fix it?**
A negative return value from `probe_irq_off()` means **multiple IRQ lines** were activated during the probing window (ambiguous detection). To fix it: retry the probe in a bounded loop (e.g., up to 5 times, as `short` does), ensure other noisy devices are quiet, and make sure you service/clear any pending interrupt on your device before the next attempt.

---

## Common Misconceptions to Avoid
- **Misconception:** `local_irq_disable()` disables interrupts on all CPUs.
  *Fact:* It only disables interrupts on the **current** CPU. Global `cli()`/`sti()` were removed in Linux 2.6.
- **Misconception:** A tasklet can sleep because it is a "bottom half."
  *Fact:* Tasklets run in **softirq context** and **cannot sleep**. Only **workqueues** (and threaded IRQs) run in process context and can sleep.
- **Misconception:** Passing `NULL` for `dev_id` is fine if you don't use it.
  *Fact:* For `IRQF_SHARED` (`SA_SHIRQ`), `dev_id` **must** be non-`NULL` and unique, or `request_irq()` will fail/oops.

---

## Key Points Interviewers Test
1. **Interrupt context restrictions** (no sleep, `GFP_ATOMIC`, no `copy_to_user`).
2. **Tasklet vs. Workqueue** (atomic/softirq vs. sleepable/process context).
3. **Shared interrupts** (`IRQF_SHARED`, unique `dev_id`, `IRQ_NONE` vs `IRQ_HANDLED`).
4. **Locking between ISR and process context** (`spin_lock_irqsave` / `spin_unlock_irqrestore`).
5. **Why `request_irq()` belongs in `open()`** rather than `module_init()`.
