# Chapter 5 Interview Preparation — Concurrency and Race Conditions

## Beginner Questions

**1. What is a race condition in the Linux kernel, and how can it happen even on a single-CPU system?**
- **Answer:** A race condition occurs when two or more threads of execution access shared data concurrently without synchronization, and at least one modifies it. On a single-CPU system, it can still happen if:
  1. **Kernel preemption** is enabled (the scheduler pauses Thread A inside a critical section and runs Thread B, which enters the same critical section).
  2. **Hardware interrupts (IRQs)** or softirqs/tasklets interrupt the current process and access the same shared data.

**2. What is the difference between a mutex/semaphore and a spinlock?**
- **Answer:**
  - **Mutex/Semaphore:** A *sleeping* lock. If the lock is held, the waiting thread is put to sleep and the CPU switches to another task. Can **only** be used in process context.
  - **Spinlock:** A *busy-waiting* lock. If the lock is held, the CPU spins in a tight loop checking the lock. Can be used in **interrupt/atomic context** and for very short critical sections in process context.

**3. Why should you prefer `down_interruptible()` over `down()` (or `mutex_lock_interruptible()` over `mutex_lock()`)?**
- **Answer:** `down()` puts the process into an uninterruptible sleep (`TASK_UNINTERRUPTIBLE`). If the lock is never released (or held for a long time), the user cannot kill the process with `Ctrl+C` (`SIGKILL` is also ignored until it wakes up). `down_interruptible()` allows signals to wake the process, returning `-ERESTARTSYS` so the driver can clean up and exit.

---

## Intermediate Questions

**4. Why must you NEVER sleep while holding a spinlock?**
- **Answer:**
  1. If you sleep while holding a spinlock, another CPU trying to acquire that spinlock will spin indefinitely wasting 100% CPU until you wake up.
  2. Worse, on a single-CPU system (or if the scheduler schedules another task on the *same* CPU that tries to acquire the same spinlock), the CPU will spin forever—**instant deadlock**, because the sleeping task can never be scheduled to release the lock!
  3. Kernel functions that can sleep include `kmalloc(..., GFP_KERNEL)`, `copy_to_user()`, `copy_from_user()`, `msleep()`, and `mutex_lock()`.

**5. What is the difference between `spin_lock()`, `spin_lock_bh()`, `spin_lock_irq()`, and `spin_lock_irqsave()`?**
- **Answer:**
  - `spin_lock()`: Only disables kernel preemption on the local CPU. Safe only if the lock is never accessed by any interrupt or bottom half.
  - `spin_lock_bh()`: Disables softirqs/tasklets (bottom halves) on the local CPU. Use when data is shared with a tasklet or softirq, but not a hard IRQ.
  - `spin_lock_irq()`: Disables local hardware interrupts unconditionally. Dangerous if called when interrupts were already disabled, because `spin_unlock_irq()` will unconditionally re-enable them.
  - `spin_lock_irqsave()`: Saves the current interrupt state into `unsigned long flags` and disables local IRQs. `spin_unlock_irqrestore()` restores the exact previous state. **This is the safest and most common variant for IRQ-shared locks.**

**6. What is the difference between `struct semaphore` and `struct mutex` in modern Linux kernels?**
- **Answer:** In LDD3 (2.6.10), `struct semaphore` initialized to `1` (`init_MUTEX`) was used as a mutex. In Linux 2.6.16+, `struct mutex` was introduced. `struct mutex` is smaller, faster, and enforces strict ownership (only the task that locked it can unlock it, no recursive locking), whereas `struct semaphore` is a counting semaphore with no ownership tracking.

---

## Advanced Questions

**7. Explain an ABBA deadlock and how `lockdep` detects it.**
- **Answer:** An ABBA deadlock occurs when Thread 1 acquires Lock A then tries to acquire Lock B, while Thread 2 acquires Lock B then tries to acquire Lock A. Both block forever.
  - **Prevention:** Enforce a strict global lock acquisition order (always A before B).
  - **`lockdep`:** The kernel's runtime lock validator (`CONFIG_PROVE_LOCKING`) builds a directed graph of lock acquisition orders. If it ever sees A → B and later B → A (even if no actual deadlock occurred at that moment), it immediately logs a warning with stack traces.

**8. How does Read-Copy-Update (RCU) work, and when should you use it?**
- **Answer:** RCU is a lock-free synchronization mechanism for **read-mostly** data structures (like routing tables or linked lists).
  - **Readers** call `rcu_read_lock()` (which only disables preemption) and read pointers via `rcu_dereference()`. They never block writers.
  - **Writers** allocate a new copy of the node/data, modify it, atomically update the pointer using `rcu_assign_pointer()`, and then call `synchronize_rcu()` (or `call_rcu()`) to wait until all pre-existing readers have exited their RCU read-side critical sections before freeing the old copy.

**9. When would you use `seqlock_t` instead of `rwlock_t`?**
- **Answer:** Use `seqlock_t` when reads are very frequent, writes are rare, and **writers must never be starved by readers**. Unlike `rwlock_t` (where continuous readers can starve a writer), `seqlock_t` lets writers proceed immediately. Readers check a sequence counter before and after reading; if a write happened during the read, the reader simply retries. Note: `seqlock_t` cannot protect pointers that might be freed while a reader is dereferencing them.

---

## Scenario-Based Questions

**10. Scenario: Your driver has a `write()` function that copies data from userspace using `copy_from_user()`, and an interrupt handler that reads from the same buffer. What locking primitive should you use?**
- **Answer:** You have a conflict!
  - `copy_from_user()` **can sleep** (page fault), so you **cannot** hold a spinlock while calling it.
  - The interrupt handler **cannot sleep**, so it **cannot** use a mutex.
  - **Solution:** Copy the data from userspace into a temporary kernel buffer *first* (without holding the spinlock), then acquire `spin_lock_irqsave()`, copy from the temporary buffer into the shared buffer, and release `spin_unlock_irqrestore()`.

---

## Common Misconceptions to Avoid
- ❌ *"Spinlocks are always faster than mutexes."* → Only for very short critical sections. Under heavy contention, spinning wastes 100% CPU.
- ❌ *"`atomic_t` variables don't need memory barriers for complex multi-variable invariants."* → `atomic_t` only makes operations on *that single integer* atomic.
- ❌ *"`spin_lock()` disables interrupts."* → No! Only `spin_lock_irq()` / `spin_lock_irqsave()` disable hardware interrupts.

## Key Points Interviewers Test
1. **Context awareness:** Knowing what can sleep (process context) vs. what cannot (IRQ/atomic context).
2. **Deadlock prevention:** Lock ordering, `irqsave` vs `irq`, and `lockdep`.
3. **Choosing the right primitive:** Mutex vs. Spinlock vs. `rwlock_t` vs. `atomic_t` vs. `seqlock_t` vs. RCU.
