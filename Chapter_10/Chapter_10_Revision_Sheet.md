# Chapter 10 Quick Revision Sheet — Interrupt Handling

## Key Definitions (one-liners)
- **IRQ (Interrupt Request):** Hardware signal line used by devices to request CPU attention.
- **ISR (Interrupt Service Routine):** Kernel function registered via `request_irq()` to handle an IRQ.
- **Interrupt Context:** Execution state outside any process; **cannot sleep**, **cannot access userspace**, must use `GFP_ATOMIC`.
- **Top Half:** The immediate ISR; does minimal work and schedules the bottom half.
- **Bottom Half:** Deferred work run later with interrupts enabled (Tasklet or Workqueue).
- **Tasklet:** Softirq-based bottom half; fast, **atomic (cannot sleep)**, runs on scheduling CPU.
- **Workqueue:** `kworker` thread-based bottom half; runs in **process context (can sleep)**.
- **Shared Interrupt:** Multiple devices sharing one IRQ line via `IRQF_SHARED` (`SA_SHIRQ`) and unique `dev_id`.

---

## Important APIs

| API | Purpose | Signature / Key Args | Return Value |
|---|---|---|---|
| `request_irq` | Register ISR | `(irq, handler, flags, dev_name, dev_id)` | `0` or `-EBUSY`/neg err |
| `free_irq` | Unregister ISR | `(irq, dev_id)` | `void` |
| `probe_irq_on` | Start IRQ probing | `(void)` | `unsigned long` mask |
| `probe_irq_off` | End IRQ probing | `(unsigned long mask)` | `irq` (>0), `0` (none), `<0` (ambiguous) |
| `disable_irq` | Disable IRQ & wait | `(int irq)` | `void` |
| `disable_irq_nosync` | Disable IRQ immediately | `(int irq)` | `void` |
| `enable_irq` | Re-enable IRQ | `(int irq)` | `void` |
| `local_irq_save` | Save state & disable local IRQs | `(unsigned long flags)` (by value) | `void` |
| `local_irq_restore` | Restore local IRQ state | `(unsigned long flags)` | `void` |
| `tasklet_schedule` | Schedule a tasklet | `(struct tasklet_struct *t)` | `void` |
| `schedule_work` | Queue work on default wq | `(struct work_struct *work)` | `bool` |

---

## Important Data Structures & Macros
- `irqreturn_t`: Handler return type (`IRQ_HANDLED`, `IRQ_NONE`, `IRQ_RETVAL(x)`).
- `DECLARE_TASKLET(name, func, data)`: Statically declares a tasklet.
- `struct work_struct` & `INIT_WORK(&work, func)` *(3 args in LDD3 2.6.10, 2 args in modern kernels)*.
- Flags: `IRQF_SHARED` (modern) / `SA_SHIRQ` (LDD3), `SA_INTERRUPT` (LDD3, deprecated), `SA_SAMPLE_RANDOM` (LDD3, removed).

---

## Important Commands/Tools
- `cat /proc/interrupts`: View currently registered IRQs, per-CPU counts, PIC type, and `dev_name`.
- `cat /proc/stat | grep ^intr`: View total and per-IRQ counts since boot (even for unregistered IRQs).

---

## Important Workflows
1. **Registering & Using an IRQ:** `request_irq()` in `open()` -> enable hardware IRQ -> handle in ISR (`IRQ_HANDLED`/`IRQ_NONE`) -> disable hardware IRQ -> `free_irq()` in `close()`.
2. **IRQ Probing:** `mask = probe_irq_on()` -> enable device IRQ -> trigger device -> `udelay()` -> disable device IRQ -> `irq = probe_irq_off(mask)`.
3. **Interrupt-Driven Write (`shortprint`):** `write()` copies to circular buffer -> `shortp_start_output()` arms timer & queues work -> `shortp_do_write()` strobes 1 byte -> device ACKs via IRQ -> `shortp_interrupt()` queues next work.

---

## Critical Concepts & Common Interview Points
- Never sleep in an ISR or tasklet; use a workqueue (or `request_threaded_irq`) if sleeping is needed.
- Always pass a unique, non-`NULL` `dev_id` for `IRQF_SHARED` interrupts.
- Never call `disable_irq()` while holding a spinlock that the ISR also acquires (deadlock!).
- Use `spin_lock_irqsave()` / `spin_unlock_irqrestore()` to protect data shared between process context and ISR.

---

## Chapter at a Glance

```mermaid
flowchart TD
    IRQ["Hardware IRQ"] --> ISR["Top Half (ISR)<br/>Interrupt Context"]
    ISR -->|Return| RET["IRQ_HANDLED / IRQ_NONE"]
    ISR -->|Defer Atomic| TL["Tasklet (Softirq)"]
    ISR -->|Defer Sleepable| WQ["Workqueue (kworker)"]
    ISR -->|Wake Reader/Writer| W["wait_queue_head_t"]
```
