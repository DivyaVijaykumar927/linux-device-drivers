# Chapter 5 Practice Exercises — Concurrency and Race Conditions

## Conceptual Questions
1. Explain why `dptr->data[s_pos] = kmalloc(quantum, GFP_KERNEL);` in `scull_write()` is a race condition if not protected by a lock. What is the exact consequence?
2. List 4 distinct sources of concurrency in a modern Linux kernel.
3. Why does `down_interruptible()` return `int` while `down()` returns `void`?
4. When is `complete_all()` preferred over `complete()`?

---

## Code-Based Questions
**Exercise 1:** Spot the bug in the following kernel code:
```c
spinlock_t my_lock = SPIN_LOCK_UNLOCKED;

ssize_t my_read(struct file *filp, char __user *buf, size_t count, loff_t *f_pos)
{
    spin_lock(&my_lock);
    if (copy_to_user(buf, kernel_buf, count)) {
        spin_unlock(&my_lock);
        return -EFAULT;
    }
    spin_unlock(&my_lock);
    return count;
}
```

**Exercise 2:** Fix the following ABBA deadlock risk between `func1()` and `func2()`:
```c
void func1(void) {
    mutex_lock(&lock_a);
    mutex_lock(&lock_b);
    /* work */
    mutex_unlock(&lock_b);
    mutex_unlock(&lock_a);
}

void func2(void) {
    mutex_lock(&lock_b);
    mutex_lock(&lock_a);
    /* work */
    mutex_unlock(&lock_a);
    mutex_unlock(&lock_b);
}
```

---

## Debugging Exercises
**Exercise 3:** Your kernel logs show:
`BUG: scheduling while atomic: my_driver/1234/0x00000002`
What does this message mean, and what are the top 3 likely causes in your driver?

---

## Practical Linux Exercises
1. Check if `CONFIG_PROVE_LOCKING` (`lockdep`) is enabled on your current Linux system:
   ```bash
   zgrep CONFIG_PROVE_LOCKING /proc/config.gz || grep CONFIG_PROVE_LOCKING /boot/config-$(uname -r)
   ```
2. Inspect `/proc/lockdep_stats` (if `lockdep` is enabled) to see how many locks the kernel is currently tracking.

---

## Scenario-Based Questions
**Scenario 1:** You are writing a driver for a network-like packet counter that is incremented on every hardware interrupt (100,000 times/sec) and read once per second by a `/proc` file. Should you use a `mutex`, a `spinlock_irqsave`, or `atomic_t`? Why?

---

## Solutions and Explanations

**Conceptual Answers:**
1. Two processes can both see `NULL`, both call `kmalloc()`, and the second writer overwrites the first writer's pointer, causing a **memory leak**.
2. Multiple userspace processes, SMP (multiple CPUs), kernel preemption, hardware interrupts (IRQs), deferred work (workqueues/tasklets/timers), hot-plugging.
3. `down_interruptible()` can be interrupted by a signal; it returns `-ERESTARTSYS` (non-zero) so the caller knows it did **not** acquire the semaphore. `down()` cannot be interrupted, so it always succeeds when it returns.
4. `complete_all()` is used when multiple threads are waiting on the same event (e.g., module initialization or a broadcast wakeup).

**Code-Based Answers:**
- **Exercise 1 Bug:** `copy_to_user()` can sleep (if the userspace page is swapped out and triggers a page fault). Sleeping while holding a spinlock is illegal and can deadlock the CPU! **Fix:** Use a `struct mutex` (or copy to a temporary buffer outside the spinlock).
- **Exercise 2 Fix:** Enforce a strict lock ordering—acquire `lock_a` before `lock_b` in **both** `func1()` and `func2()`.

**Debugging Answer (Exercise 3):**
- `scheduling while atomic` means the kernel tried to call `schedule()` (sleep/yield the CPU) while in atomic context (holding a spinlock, inside an IRQ handler, or with preemption disabled).
- Top 3 causes: (1) Calling `kmalloc(..., GFP_KERNEL)` while holding a spinlock; (2) Calling `copy_to_user()`/`copy_from_user()` while holding a spinlock; (3) Calling `mutex_lock()`/`down()`/`msleep()` inside an interrupt handler or while holding a spinlock.

**Scenario 1 Answer:**
- Use **`atomic_t`** (e.g., `atomic_inc(&pkt_count)` in the IRQ handler and `atomic_read(&pkt_count)` in `/proc`). It uses a single hardware atomic instruction with zero locking overhead and works safely in interrupt context.
