# Chapter 7 Interview Preparation — Time, Delays, and Deferred Work

## Beginner Questions

### 1. What is `jiffies` and what is `HZ` in the Linux kernel?
**Answer:**
- **`HZ`** is a compile-time kernel constant representing the number of timer interrupts per second (e.g., 100, 250, or 1000).
- **`jiffies`** is a global `volatile unsigned long` variable incremented by 1 on every timer interrupt, representing the number of ticks since system boot.

### 2. Why should you never compare `jiffies` using `<` or `>`?
**Answer:**
On 32-bit systems with `HZ = 1000`, `jiffies` wraps around from `0xFFFFFFFF` to `0` roughly every 49.7 days. Direct comparison (`jiffies > timeout`) fails when one value has wrapped around and the other hasn't. Always use `time_after(a, b)`, `time_before(a, b)`, `time_after_eq(a, b)`, or `time_before_eq(a, b)`, which use signed two's-complement subtraction to handle wrap-around safely.

### 3. What is the difference between `udelay()` and `msleep()`?
**Answer:**
- **`udelay(usecs)`** is a **busy-wait** loop calibrated using `loops_per_jiffy`. It burns 100% CPU, does not sleep, and **can** be called in atomic/interrupt context.
- **`msleep(msecs)`** puts the current process to **sleep** (uninterruptible) and yields the CPU to the scheduler. It **cannot** be called in atomic/interrupt context.

---

## Intermediate Questions

### 4. Compare Kernel Timers, Tasklets, and Workqueues.
**Answer:**

| Feature | Kernel Timer (`timer_list`) | Tasklet (`tasklet_struct`) | Workqueue (`work_struct`) |
|---|---|---|---|
| **Execution Context** | Softirq (Atomic) | Softirq (Atomic) | Process Context (`kworker`) |
| **Can Sleep?** | **No** | **No** | **Yes** |
| **Can Use Mutexes?** | **No** (use spinlocks) | **No** (use spinlocks) | **Yes** |
| **When Does It Run?** | At a specific future `jiffies` | ASAP after scheduling | Scheduled by CFS/scheduler |
| **Modern Status** | Active | Deprecated (use threaded IRQs) | Active |

### 5. Why must you use `del_timer_sync()` instead of `del_timer()` in a module's `__exit` function?
**Answer:**
`del_timer()` only removes the timer from the pending list; if the timer's callback is *currently executing* on another CPU, `del_timer()` returns immediately. If the module then unloads and frees memory, the running timer callback will hit a **use-after-free** / kernel oops. `del_timer_sync()` waits until any currently executing instance of the timer callback on all CPUs has finished.

### 6. How do you safely read `jiffies_64` on a 32-bit system?
**Answer:**
Use `get_jiffies_64()`. On 32-bit architectures, reading a 64-bit variable is not atomic (it requires two 32-bit loads), so a timer interrupt could update it mid-read. `get_jiffies_64()` uses a `seqlock` internally to guarantee a consistent 64-bit read.

---

## Advanced Questions

### 7. Why are Tasklets deprecated in modern Linux kernels (5.9+)?
**Answer:**
Tasklets run in `TASKLET_SOFTIRQ` context, which has higher priority than normal user-space processes. Heavy tasklet execution can starve user-space tasks and introduce high scheduling latency. Additionally, tasklets are serialized per-tasklet, limiting multi-core scalability. Modern drivers use **threaded IRQs** (`request_threaded_irq()`) or **workqueues** (`alloc_workqueue()`), which run in process context and are subject to normal kernel scheduling.

### 8. What happens if you call `schedule_timeout(100)` without setting the task state first?
**Answer:**
If `current->state` is still `TASK_RUNNING` when `schedule_timeout()` is called, the scheduler sees that the task is still runnable and `schedule_timeout()` returns **immediately** without sleeping! You must always call `set_current_state(TASK_INTERRUPTIBLE)` (or `TASK_UNINTERRUPTIBLE`) before `schedule_timeout()`.

---

## Scenario-Based Questions

### 9. Scenario: Your interrupt handler needs to read 64 bytes from an I2C sensor, which takes 5 ms and requires sleeping. How do you design this?
**Answer:**
1. **Top Half (IRQ Handler):** Acknowledge the interrupt on the hardware and call `schedule_work(&my_work)` (or use `request_threaded_irq()`). Return `IRQ_HANDLED` immediately.
2. **Bottom Half (Workqueue Handler):** Runs in `kworker` process context, where it can safely call I2C functions that sleep (`msleep()`, `mutex_lock()`).

---

## Common Misconceptions to Avoid
- **Misconception:** "I can use `msleep(1)` inside a spinlock." -> **False!** Holding a spinlock puts you in atomic context; calling `msleep()` causes a *"scheduling while atomic"* panic.
- **Misconception:** "Kernel timers are periodic by default." -> **False!** Kernel timers are one-shot; you must call `mod_timer()` inside the callback to re-arm them.
