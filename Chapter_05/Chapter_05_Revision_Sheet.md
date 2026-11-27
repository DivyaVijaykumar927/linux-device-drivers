# Chapter 5 Quick Revision Sheet — Concurrency and Race Conditions

## Key Definitions (One-Liners)
- **Race Condition:** Uncontrolled concurrent access to shared data where outcome depends on execution timing.
- **Semaphore (`struct semaphore`):** Sleeping lock with an integer counter and wait queue.
- **Mutex (`struct mutex`):** Modern binary sleeping lock with strict ownership.
- **Completion (`struct completion`):** Lightweight one-time "task finished" signal between threads.
- **Spinlock (`spinlock_t`):** Busy-waiting lock for atomic/interrupt context or very short critical sections.
- **ABBA Deadlock:** Thread 1 holds A & wants B; Thread 2 holds B & wants A.
- **Seqlock (`seqlock_t`):** Lock-free reader, writer-priority lock using a sequence counter.
- **RCU (Read-Copy-Update):** Lock-free read-mostly synchronization; writers copy, update, swap pointer, and wait for readers to finish.

---

## Important APIs
| API | Purpose | Return Value |
|---|---|---|
| `down_interruptible(&sem)` | Acquire semaphore (interruptible sleep) | `0` on success, `-ERESTARTSYS` on signal |
| `up(&sem)` | Release semaphore & wake waiter | `void` |
| `mutex_lock_interruptible(&m)` | Acquire modern mutex (interruptible) | `0` on success, `-EINTR` on signal |
| `wait_for_completion(&c)` | Wait for `complete()` signal | `void` |
| `complete(&c)` / `complete_all(&c)` | Wake one / all waiters | `void` |
| `spin_lock_irqsave(&lock, flags)` | Acquire spinlock & save/disable local IRQs | `void` |
| `spin_unlock_irqrestore(&lock, flags)` | Release spinlock & restore local IRQs | `void` |
| `atomic_inc(&v)` / `atomic_dec_and_test(&v)` | Atomic increment / decrement-and-test-zero | `void` / `int` (true if 0) |
| `read_seqbegin(&s)` / `read_seqretry(&s, seq)` | Seqlock reader loop | `unsigned int` / `int` (retry if 1) |
| `rcu_read_lock()` / `rcu_read_unlock()` | Enter/exit RCU read-side critical section | `void` |

---

## Important Data Structures
- `struct semaphore` (`<linux/semaphore.h>`) — Counting semaphore + wait queue.
- `struct mutex` (`<linux/mutex.h>`) — Modern mutual exclusion lock.
- `struct rw_semaphore` (`<linux/rwsem.h>`) — Reader/writer sleeping lock.
- `struct completion` (`<linux/completion.h>`) — Thread completion signaling.
- `spinlock_t` / `rwlock_t` (`<linux/spinlock.h>`) — Busy-waiting locks.
- `atomic_t` (`<linux/atomic.h>`) — Atomic integer counter.
- `seqlock_t` (`<linux/seqlock.h>`) — Sequence lock.

---

## Critical Concepts
1. **Golden Rule of Spinlocks:** **NEVER sleep** while holding a spinlock.
2. **IRQ-Shared Spinlocks:** Always use `spin_lock_irqsave()` / `spin_unlock_irqrestore()`.
3. **Lock Ordering:** Always acquire multiple locks in the exact same global order to prevent ABBA deadlocks.
4. **Minimize Sharing:** No shared data = no race conditions.

---

## Chapter at a Glance
```mermaid
flowchart LR
    C["Concurrency & Race Conditions"] --> L["Locking Primitives"]
    C --> LF["Lock-Free Alternatives"]
    L --> S["Sleeping Locks<br/>(Process Context)"]
    L --> SP["Spinning Locks<br/>(Atomic / IRQ Context)"]
    S --> M["Mutex / Semaphore / rw_semaphore"]
    S --> CO["Completion"]
    SP --> SL["spinlock_t / rwlock_t"]
    LF --> AT["atomic_t & bitops"]
    LF --> SQ["seqlock_t"]
    LF --> RCU["RCU"]
```
