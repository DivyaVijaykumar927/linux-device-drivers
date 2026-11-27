# Chapter 7 Practice Exercises — Time, Delays, and Deferred Work

## Conceptual Questions
1. Explain why `HZ` is not fixed across all Linux architectures and how `msecs_to_jiffies()` solves portability issues.
2. What is the difference between `ktime_get()` and `ktime_get_real_ts64()`? When would you use each?
3. Why can a workqueue handler call `kmalloc(size, GFP_KERNEL)` while a tasklet or timer callback must use `GFP_ATOMIC`?

## Code-Based Questions
4. **Fix the Bug:** Spot the two bugs in the following code snippet:
   ```c
   unsigned long timeout = jiffies + 5 * HZ;
   while (jiffies < timeout) {
       if (device_ready())
           break;
   }
   ```
5. **Write a Periodic Timer:** Write a minimal kernel module using `timer_setup()`, `mod_timer()`, and `del_timer_sync()` that logs `"Heartbeat"` every 2 seconds and cleans up safely on `rmmod`.

## Debugging Exercises
6. A driver developer calls `msleep(10)` inside a `tasklet_struct` handler. What kernel error will appear in `dmesg`, and how do you fix it?
7. A driver uses `schedule_timeout(HZ)` to sleep for 1 second, but it returns in 0 milliseconds. What line of code did the developer forget?

## Practical Linux Exercises
8. Check the `HZ` value of your running Linux kernel using `/boot/config-$(uname -r)` (`grep CONFIG_HZ /boot/config-$(uname -r)`).
9. Inspect `/proc/timer_list` and `/proc/interrupts` (look for `LOC` / local timer interrupts) to see timer ticks in action.

---

## Solutions and Explanations
1. Different architectures optimize for power vs. latency (e.g., 100 Hz on servers/embedded, 250–1000 Hz on desktops). `msecs_to_jiffies()` automatically converts milliseconds to ticks regardless of `HZ`.
2. `ktime_get()` is monotonic (never jumps backward if NTP adjusts the clock), ideal for measuring intervals. `ktime_get_real_ts64()` gives wall-clock time.
3. `GFP_KERNEL` may sleep to reclaim memory; only process context (workqueues) can sleep. Tasklets and timers run in atomic softirq context.
4. **Bugs:** (a) `jiffies < timeout` is not wrap-around safe—use `time_before(jiffies, timeout)`. (b) Tight busy-wait without `cpu_relax()` or `msleep()`—burns 100% CPU.
5. See `Chapter_07_Complete_Notes.md` Section 5 for the complete `timer_setup()` / `mod_timer()` / `del_timer_sync()` example.
6. `BUG: scheduling while atomic`. Fix by moving the sleeping code to a **workqueue** (`schedule_work()`).
7. They forgot `set_current_state(TASK_INTERRUPTIBLE);` (or `TASK_UNINTERRUPTIBLE`) before calling `schedule_timeout(HZ)`.
