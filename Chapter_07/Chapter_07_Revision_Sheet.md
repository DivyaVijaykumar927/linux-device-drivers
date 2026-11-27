# Chapter 7 Quick Revision Sheet — Time, Delays, and Deferred Work

## Key Definitions (One-Liners)
- **`HZ`**: Timer interrupts per second (kernel tick rate).
- **`jiffies`**: Global `unsigned long` counter incremented every timer tick since boot.
- **`udelay()` / `ndelay()`**: Busy-wait delays for atomic/short waits.
- **`msleep()`**: Sleeping delay for process context (yields CPU).
- **Kernel Timer (`timer_list`)**: One-shot callback running in softirq (atomic) context at a future `jiffies`.
- **Tasklet (`tasklet_struct`)**: Serialized softirq bottom-half (atomic context, deprecated in 5.9+).
- **Workqueue (`work_struct`)**: Deferred work running in `kworker` **process context** (can sleep).

## Important APIs

| API | Purpose | Context |
|---|---|---|
| `time_after(a, b)` / `time_before(a, b)` | Wrap-around-safe `jiffies` comparison | Any |
| `msecs_to_jiffies(ms)` | Convert milliseconds to `jiffies` | Any |
| `get_jiffies_64()` | Atomic 64-bit `jiffies` read on 32-bit CPUs | Any |
| `ktime_get()` | Modern monotonic high-res time | Any |
| `udelay(us)` / `ndelay(ns)` | Short busy-wait | Any (Atomic OK) |
| `msleep(ms)` / `msleep_interruptible(ms)` | Long sleeping delay | **Process only** |
| `timer_setup()` / `mod_timer()` / `del_timer_sync()` | Create, arm, and safely delete kernel timer | Any (callback is atomic) |
| `INIT_WORK()` / `schedule_work()` | Initialize and queue work on `system_wq` | Any (handler is process ctx) |
| `alloc_workqueue()` / `destroy_workqueue()` | Create/destroy custom workqueue | Process |

## Critical Concepts
1. **Never compare `jiffies` with `<` or `>`** — always use `time_before()` / `time_after()`.
2. **Never sleep in atomic context** (IRQ handlers, tasklets, timers, spinlocks).
3. **Always use `del_timer_sync()`** in cleanup paths to prevent use-after-free on SMP.
4. **Workqueues = Process Context (can sleep)**; **Timers & Tasklets = Softirq Context (cannot sleep)**.

## Chapter at a Glance

```mermaid
flowchart LR
    T["Timekeeping: HZ, jiffies, ktime_get"] --> D["Delays"]
    D --> D1["Short/Atomic: udelay, ndelay"]
    D --> D2["Long/Process: msleep, schedule_timeout"]
    T --> DW["Deferred Work"]
    DW --> DW1["Future Time: Kernel Timers (Softirq)"]
    DW --> DW2["ASAP Atomic: Tasklets (Softirq)"]
    DW --> DW3["Can Sleep: Workqueues (Process Ctx)"]
```
