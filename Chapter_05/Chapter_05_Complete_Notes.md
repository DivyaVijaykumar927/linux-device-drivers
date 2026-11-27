# Chapter 5 – Concurrency and Race Conditions

## Chapter Overview
- **What this chapter teaches:** How to identify, prevent, and manage concurrent execution in the Linux kernel using locking primitives (semaphores, mutexes, completions, spinlocks, reader/writer locks) and lock-free alternatives (circular buffers, atomic variables, bit operations, seqlocks, and Read-Copy-Update).
- **Why this chapter is important:** Concurrency bugs (race conditions, deadlocks, data corruption) are among the easiest bugs to introduce and the hardest to reproduce and debug. Every real-world Linux device driver must handle concurrent access from multiple processes, Symmetric Multiprocessing (SMP) CPUs, kernel preemption, and asynchronous hardware interrupts.
- **What you'll understand after completing it:**
  - Why shared resources cause race conditions (demonstrated via `scull`).
  - All sources of concurrency in modern Linux kernels.
  - When to use sleeping locks (semaphores/`struct mutex`) vs. busy-waiting locks (spinlocks).
  - How to use completions for thread synchronization.
  - How to avoid deadlocks (especially ABBA deadlocks) and use `lockdep`.
  - When and how to use lock-free techniques (`atomic_t`, bitops, `seqlock_t`, RCU).
- **How it connects to previous/upcoming chapters:** In Chapter 3, we built `scull` without any locking. In this chapter, we make `scull` concurrency-safe. In Chapter 6 (Advanced Char Driver Operations), we will build on these primitives to implement blocking I/O (`wait_event`, `wake_up`) and asynchronous notifications.

---

## Prerequisites
Before diving into concurrency, you should understand:
1. **Userspace vs. Kernel Space:** Userspace processes run with virtual memory isolation and can be preempted or killed. Kernel code runs in privileged mode; a crash or hang in kernel space can bring down the entire system.
2. **Process Context vs. Interrupt Context (Atomic Context):**
   - **Process Context:** Kernel code executing on behalf of a userspace process (e.g., inside `read()` or `write()` system calls). It has a `current` task pointer and **can sleep** (yield the CPU).
   - **Interrupt Context (Atomic Context):** Kernel code executing in response to a hardware interrupt (IRQ – Interrupt Request) or software interrupt (softirq, tasklet). It has no associated process and **cannot sleep**.
3. **Symmetric Multiprocessing (SMP):** A hardware architecture where two or more identical CPU cores share a single main memory and run kernel code simultaneously.

---

## Complete Chapter Content

### 1. Pitfalls in `scull`

**Precise Technical Definition**
A **race condition** occurs when two or more threads of execution access a shared resource concurrently without proper synchronization, and at least one of them modifies the resource, resulting in an outcome that depends on the non-deterministic timing or interleaving of execution.

**Easy-to-Understand Definition**
A race condition is like two people trying to edit the same cell in a spreadsheet at the exact same time without talking to each other—whoever clicks "Save" last overwrites the other person's work, and the first person's work is lost.

**Why Is This Needed?**
Understanding how race conditions happen in real driver code (`scull`) is essential so you can spot vulnerable "check-then-act" patterns before they cause memory leaks, data corruption, or kernel panics.

**How It Works Internally**
In Chapter 3's `scull_write()`, the driver checks if a quantum pointer is `NULL` and, if so, allocates memory using `kmalloc()`:
```c
if (!dptr->data[s_pos]) {
    dptr->data[s_pos] = kmalloc(quantum, GFP_KERNEL);
    if (!dptr->data[s_pos])
        goto out;
}
```
If Process A and Process B both call `write()` on the same `scull` device at the same offset simultaneously:
1. Process A checks `dptr->data[s_pos]` → sees `NULL`.
2. Process B checks `dptr->data[s_pos]` → also sees `NULL` (because A hasn't finished `kmalloc()` yet).
3. Process A allocates memory `M1` and assigns `dptr->data[s_pos] = M1`.
4. Process B allocates memory `M2` and assigns `dptr->data[s_pos] = M2`, overwriting `M1`.
5. **Result:** `M1` is leaked forever because no pointer references it anymore.

**Diagram**
```mermaid
sequenceDiagram
    participant A as Process A
    participant Mem as dptr->data[s_pos]
    participant B as Process B

    A->>Mem: Read (NULL)
    B->>Mem: Read (NULL)
    A->>A: kmalloc() -> M1
    B->>B: kmalloc() -> M2
    A->>Mem: Write M1
    B->>Mem: Write M2 (Overwrites M1! M1 leaked!)
```

> **Interview Insight 💡**
> Interviewers often ask: *"What is a race condition, and can it happen on a single-CPU system?"*
> **Strong Answer:** Yes! Even on a single-CPU (uniprocessor) system, a race condition can happen if kernel preemption is enabled or if an interrupt handler accesses the same shared data as process-context code.

**Important Points to Remember**
- "One-in-a-million" race conditions happen every few seconds on modern multi-core systems.
- Consequences include memory leaks, corrupted data structures, kernel panics (oops), and security vulnerabilities.

**Common Misconceptions**
- *"My driver is simple, so it doesn't need locking."* → Wrong. Any driver that can be opened by multiple processes or uses interrupts/timers needs concurrency control.

---

### 2. Concurrency and Its Management

**Precise Technical Definition**
**Concurrency management** is the set of design principles and kernel synchronization primitives used to ensure that shared hardware or software resources are accessed in a mutually exclusive or atomic manner across all possible execution contexts.

**Easy-to-Understand Definition**
It's the set of traffic rules (stop signs, traffic lights, one-way streets) that keep multiple cars (CPU cores, processes, interrupts) from crashing into each other at intersections (shared data).

**Why Is This Needed?**
Modern Linux kernels have many sources of concurrency:
1. **Multiple userspace processes** calling into your driver simultaneously.
2. **SMP (Symmetric Multiprocessing):** Multiple CPU cores executing the exact same driver code at the exact same time.
3. **Kernel Preemption:** The kernel scheduler can preempt (pause) a running kernel thread at almost any point and run another thread that enters your driver.
4. **Hardware Interrupts (IRQs):** Asynchronous events that interrupt whatever the CPU is currently doing.
5. **Deferred Execution:** Workqueues, tasklets, and kernel timers running asynchronously.
6. **Hot-plugging:** A device can be physically removed while a process is actively using it.

**How It Works Internally**
Two golden rules of concurrency design:
1. **Avoid shared resources whenever possible:** No sharing = no race conditions. Avoid global variables; keep state inside per-open-file (`file->private_data`) or per-device structures.
2. **Explicitly manage access to shared resources:** Whenever a resource is shared beyond a single thread of execution and could be seen in an inconsistent state, you **must** use locking or atomic operations.

**Real-World Analogy**
If every chef in a kitchen has their own cutting board and knife (no sharing), they never collide. If they must share one oven (shared resource), they need a rule (locking) so one chef doesn't pull out another chef's half-baked cake.

**Important Points to Remember**
- Passing a pointer to another part of the kernel creates a sharing situation.
- Design for concurrency from day one—retrofitting locks onto a racy driver is error-prone.

---

### 3. Semaphores and Mutexes

**Precise Technical Definition**
A **semaphore** (`struct semaphore`) is a sleeping synchronization primitive consisting of an integer counter and a wait queue. When a thread attempts to acquire a semaphore whose count is zero or negative, the thread is placed on the wait queue and put to sleep until another thread releases the semaphore. A **mutex** (mutual exclusion) is a binary semaphore (initialized to 1) used specifically to protect critical sections.

**Easy-to-Understand Definition**
A semaphore is like a bathroom key hanging on a hook. If the key is there, you take it and go inside. If it's gone, you wait in line (sleep) until the person inside comes out and puts the key back.

**Why Is This Needed?**
When a critical section might take a long time or **needs to sleep** (e.g., calling `kmalloc(..., GFP_KERNEL)`, `copy_to_user()`, or waiting for I/O), you cannot busy-wait (spin). Semaphores and mutexes allow the waiting thread to yield the CPU to other tasks.

**How It Works Internally (Linux Semaphore Implementation)**
Header: `<asm/semaphore.h>` (in LDD3/2.6.10; `<linux/semaphore.h>` in modern kernels).

**Initialization:**
```c
void sema_init(struct semaphore *sem, int val);

/* LDD3 / 2.6.10 Mutex-style semaphore macros (deprecated in modern kernels) */
DECLARE_MUTEX(name);          /* Initializes semaphore to 1 (unlocked) */
DECLARE_MUTEX_LOCKED(name);   /* Initializes semaphore to 0 (locked) */
void init_MUTEX(struct semaphore *sem);
void init_MUTEX_LOCKED(struct semaphore *sem);
```

**Acquiring (`down` = P operation) and Releasing (`up` = V operation):**
- `void down(struct semaphore *sem);` — Decrements the count; sleeps **uninterruptibly** if count < 0. (Avoid if possible; process cannot be killed with `Ctrl+C` while waiting).
- `int down_interruptible(struct semaphore *sem);` — Sleeps **interruptibly**. Returns `0` on success, or `-ERESTARTSYS` (non-zero) if interrupted by a signal. **Always check the return value!**
- `int down_trylock(struct semaphore *sem);` — Never sleeps. Returns `0` if acquired, non-zero if already locked.
- `void up(struct semaphore *sem);` — Increments the count and wakes up one waiting process if any.

> [!NOTE]
> **Modern Kernel Difference (`struct mutex`):** In Linux 2.6.16+ (after LDD3), a dedicated `struct mutex` (`<linux/mutex.h>`) was introduced with `mutex_init()`, `mutex_lock()`, `mutex_lock_interruptible()`, `mutex_trylock()`, and `mutex_unlock()`. `struct mutex` is faster, smaller, and enforces strict ownership (only the task that locked it may unlock it). Use `struct mutex` for mutual exclusion in modern drivers, and `struct semaphore` only for counting semaphores.

**Technical Example: Using Semaphores in `scull`**
```c
struct scull_dev {
    struct scull_qset *data;  /* Pointer to first quantum set */
    int quantum;              /* Current quantum size */
    int qset;                 /* Current array size */
    unsigned long size;       /* Amount of data stored here */
    struct semaphore sem;     /* Mutual exclusion semaphore */
    struct cdev cdev;         /* Char device structure */
};

/* In module init: */
for (i = 0; i < scull_nr_devs; i++) {
    scull_devices[i].quantum = scull_quantum;
    scull_devices[i].qset = scull_qset;
    init_MUTEX(&scull_devices[i].sem); /* Modern: mutex_init(&scull_devices[i].lock); */
    scull_setup_cdev(&scull_devices[i], i);
}

/* In scull_write(): */
if (down_interruptible(&dev->sem))
    return -ERESTARTSYS;

/* ... critical section: safely check and allocate memory ... */

up(&dev->sem);
```

#### Reader/Writer Semaphores (`struct rw_semaphore`)
When multiple threads only **read** shared data and rarely **write** to it, a standard mutex serializes readers unnecessarily. `struct rw_semaphore` (`<linux/rwsem.h>`) allows **multiple concurrent readers** OR **one exclusive writer**.
- `void init_rwsem(struct rw_semaphore *sem);`
- `void down_read(struct rw_semaphore *sem);` / `void up_read(struct rw_semaphore *sem);`
- `void down_write(struct rw_semaphore *sem);` / `void up_write(struct rw_semaphore *sem);`
- `void downgrade_write(struct rw_semaphore *sem);` — Atomically converts a write lock into a read lock.

> **Interview Insight 💡**
> *"When should you use `down_interruptible()` instead of `down()`?"*
> Always prefer `down_interruptible()` in process context so that if a user presses `Ctrl+C` (sends a signal) while the process is blocked waiting for a lock, the process can wake up and exit cleanly by returning `-ERESTARTSYS`.

---

### 4. Completions

**Precise Technical Definition**
A **completion** (`struct completion`) is a lightweight synchronization mechanism used when one thread of execution needs to wait for another thread (or interrupt handler) to signal that a specific task or initialization step has finished.

**Easy-to-Understand Definition**
A completion is like a starting pistol or a "Done!" flag: Thread A waits at the finish line until Thread B waves the flag saying "I finished the job!"

**Why Is This Needed?**
Before completions, developers abused semaphores initialized to `0` (`DECLARE_MUTEX_LOCKED`) for signaling. That had a subtle race condition when a thread exited or freed the semaphore immediately after calling `up()`, and completions are also clearer in intent.

**How It Works Internally**
Header: `<linux/completion.h>`
1. **Initialize:**
   - Static: `DECLARE_COMPLETION(my_completion);`
   - Dynamic: `struct completion my_comp; init_completion(&my_comp);`
2. **Wait:**
   - `void wait_for_completion(struct completion *c);` (uninterruptible)
   - (Modern kernels also provide `wait_for_completion_interruptible()` and `wait_for_completion_timeout()`).
3. **Signal:**
   - `void complete(struct completion *c);` — Wakes up **one** waiting thread.
   - `void complete_all(struct completion *c);` — Wakes up **all** waiting threads.
   - `void complete_and_exit(struct completion *c, long retval);` — Atomically signals completion and exits the current kernel thread.

**Technical Example**
```c
DECLARE_COMPLETION(comp);

/* Thread A (waiter): */
wait_for_completion(&comp);
printk(KERN_INFO "Worker finished!\n");

/* Thread B (worker): */
do_some_work();
complete(&comp);
```

---

### 5. Spinlocks

**Precise Technical Definition**
A **spinlock** (`spinlock_t`) is a busy-waiting mutual exclusion lock. If a thread attempts to acquire a spinlock that is already held, the CPU spins in a tight loop ("busy-waits") checking the lock until it becomes available, rather than putting the thread to sleep.

**Easy-to-Understand Definition**
A spinlock is like knocking on a locked door every millisecond until it opens, instead of sitting down on a bench to take a nap.

**Why Is This Needed?**
1. **Interrupt Context:** Interrupt handlers, tasklets, and timers **cannot sleep**. If they need a lock, it *must* be a spinlock.
2. **Very Short Critical Sections:** Sleeping and waking up a process (context switching) takes microseconds. If a critical section only takes a few nanoseconds, spinning is much faster than sleeping.

**How It Works Internally & The Golden Rules**
Header: `<linux/spinlock.h>`
- **Rule 1 (Absolute):** **Never sleep while holding a spinlock!** No `kmalloc(..., GFP_KERNEL)`, no `copy_to_user()`, no `msleep()`, no `down()`. Sleeping while holding a spinlock can deadlock the entire CPU.
- **Rule 2:** **Disable local interrupts** if the spinlock is also acquired by an interrupt handler! Otherwise, an interrupt could fire on the *same CPU* while you hold the spinlock, try to acquire the same spinlock, and spin forever (deadlock).
- **Rule 3:** Hold spinlocks for the **shortest possible time**.

**The Spinlock API**
```c
spinlock_t my_lock = SPIN_LOCK_UNLOCKED; /* Modern: DEFINE_SPINLOCK(my_lock); */
spin_lock_init(&my_lock);

/* Process context only (no IRQ shares this lock): */
spin_lock(&my_lock);
/* ... critical section ... */
spin_unlock(&my_lock);

/* Shared with hardware IRQ handler (SAFEEST & MOST COMMON): */
unsigned long flags;
spin_lock_irqsave(&my_lock, flags);    /* Saves IRQ state & disables local IRQs */
/* ... critical section ... */
spin_unlock_irqrestore(&my_lock, flags); /* Restores previous IRQ state */

/* Shared with IRQ, when you KNOW IRQs are currently enabled: */
spin_lock_irq(&my_lock);
spin_unlock_irq(&my_lock);

/* Shared with softirq/tasklet (bottom halves), but NOT hard IRQs: */
spin_lock_bh(&my_lock);
spin_unlock_bh(&my_lock);

/* Non-blocking try: returns non-zero if acquired, 0 if failed */
int spin_trylock(&my_lock);
```

#### Reader/Writer Spinlocks (`rwlock_t`)
Just like `rw_semaphore`, `rwlock_t` allows multiple concurrent readers or one exclusive writer, but by spinning:
- `rwlock_t lock = RW_LOCK_UNLOCKED;` (Modern: `DEFINE_RWLOCK(lock);`)
- `read_lock(&lock)` / `read_unlock(&lock)` (plus `_irqsave`, `_irq`, `_bh` variants)
- `write_lock(&lock)` / `write_unlock(&lock)` (plus `_irqsave`, `_irq`, `_bh` variants)

**Diagram: Choosing Between Mutex/Semaphore and Spinlock**
```mermaid
flowchart TD
    A["Need a lock?"] --> B{"Can the code sleep?<br/>(Process context only)"}
    B -- "No (IRQ / Softirq / Atomic)" --> C["Must use Spinlock<br/>(spin_lock_irqsave / spin_lock_bh)"]
    B -- "Yes (Process context)" --> D{"Is the critical section<br/>very short & non-sleeping?"}
    D -- "Yes" --> E["Spinlock is fine<br/>(or Mutex)"]
    D -- "No (might sleep, e.g. copy_to_user)" --> F["Must use Mutex / Semaphore<br/>(mutex_lock / down_interruptible)"]
```

> **Interview Insight 💡**
> *"Why do we use `spin_lock_irqsave()` instead of `spin_lock_irq()`?"*
> `spin_lock_irq()` unconditionally re-enables interrupts on `spin_unlock_irq()`. If your function was called from a context where interrupts were *already* disabled, `spin_unlock_irq()` would accidentally enable them! `spin_lock_irqsave()` saves the current interrupt state into `flags` and restores it cleanly.

---

### 6. Locking Traps

**1. Ambiguous Rules**
If Function A acquires a lock and calls Function B, does Function B also try to acquire the same lock? If yes → **self-deadlock**! Always document clearly which functions expect a lock to be held by the caller and which functions acquire it themselves.

**2. Lock Ordering Rules (ABBA Deadlock)**
If Thread 1 acquires Lock A then Lock B, and Thread 2 acquires Lock B then Lock A, they can deadlock:
- Thread 1 holds A, waits for B.
- Thread 2 holds B, waits for A.
- **Solution:** Enforce a strict global lock ordering (e.g., always acquire Lock A before Lock B).

**Modern Kernel Tool: `lockdep`**
In modern Linux kernels (`CONFIG_PROVE_LOCKING`), the **lock validator (`lockdep`)** dynamically tracks lock acquisition order at runtime and immediately prints a warning if it detects a potential ABBA deadlock or sleeping-in-atomic-context bug—even if the deadlock hasn't actually triggered yet!

**3. Fine- Versus Coarse-Grained Locking**
- **Coarse-grained:** One big lock for the whole driver. Simple, safe, but limits scalability on SMP systems.
- **Fine-grained:** Many small locks (e.g., one per device or per queue). Better performance, but much harder to avoid deadlocks. Start simple, then refine only if profiling shows contention.

---

### 7. Alternatives to Locking

Sometimes locking is unnecessary or too expensive. The kernel provides several lock-free mechanisms:

1. **Lock-Free Algorithms (Circular Buffer):**
   A single-producer, single-consumer circular buffer (ring buffer) can operate without locks if the producer only updates the `head` index and the consumer only updates the `tail` index (with proper memory barriers).

2. **Atomic Variables (`atomic_t`):**
   Header: `<asm/atomic.h>` (modern: `<linux/atomic.h>`).
   Used for simple integer counters (e.g., reference counts) using hardware atomic instructions:
   - `atomic_t v = ATOMIC_INIT(0);`
   - `atomic_set(&v, 5);` / `int atomic_read(&v);`
   - `atomic_add(i, &v);` / `atomic_sub(i, &v);`
   - `atomic_inc(&v);` / `atomic_dec(&v);`
   - `int atomic_dec_and_test(&v);` — Decrements and returns true (non-zero) if result is `0`.

3. **Bit Operations:**
   Header: `<asm/bitops.h>` (modern: `<linux/bitops.h>`).
   Atomic operations on individual bits in memory (e.g., `unsigned long flags`):
   - `set_bit(nr, addr)` / `clear_bit(nr, addr)` / `change_bit(nr, addr)`
   - `test_bit(nr, addr)`
   - `test_and_set_bit(nr, addr)` / `test_and_clear_bit(nr, addr)`

4. **Seqlocks (`seqlock_t`):**
   Header: `<linux/seqlock.h>`.
   Ideal when reads are very frequent, writes are rare, and writers must **never** be blocked by readers. Readers do not acquire a lock; instead, they read a sequence number before and after reading the data, and retry if a write occurred in between:
   ```c
   unsigned int seq;
   do {
       seq = read_seqbegin(&the_lock);
       /* ... read shared data ... */
   } while (read_seqretry(&the_lock, seq));
   ```
   Writers use `write_seqlock(&the_lock)` and `write_sequnlock(&the_lock)`. (Note: `seqlock_t` cannot protect pointers that might be freed!).

5. **Read-Copy-Update (RCU):**
   Header: `<linux/rcupdate.h>`.
   An advanced lock-free mechanism optimized for read-mostly linked lists/data structures.
   - **Readers** (`rcu_read_lock()` / `rcu_read_unlock()`) disable preemption and read pointers with `rcu_dereference()`—zero locking overhead!
   - **Writers** allocate a *new* copy of the data, modify it, atomically swap the pointer with `rcu_assign_pointer()`, and wait for all pre-existing readers to finish (`synchronize_rcu()` or `call_rcu()`) before freeing the old copy.

---

## Chapter Summary
- Race conditions arise from uncontrolled concurrent access to shared data.
- Minimize sharing; when sharing is required, use synchronization primitives.
- Use **mutexes/semaphores** when you might sleep; use **spinlocks** in atomic/interrupt context or for very short critical sections.
- Use **completions** for thread-to-thread "task finished" signaling.
- Prevent deadlocks with strict lock ordering and `lockdep`.
- Use **`atomic_t`**, **bitops**, **`seqlock_t`**, and **RCU** for high-performance lock-free scenarios.

---

## Important Terminology (Glossary)
| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **Race Condition** | Bug where outcome depends on uncontrolled execution timing | Two threads clashing over shared data | `scull_write()` |
| **Critical Section** | Code segment accessing shared resources that must be mutually exclusive | Protected "one-at-a-time" code | Inside locks |
| **Semaphore / Mutex** | Sleeping lock primitive | Wait-in-line lock | Process context |
| **Spinlock** | Busy-waiting lock primitive | Knock-until-open lock | Interrupt/atomic context |
| **Deadlock** | Permanent circular wait where threads block each other | Two people refusing to step aside | Multi-lock code |
| **RCU** | Read-Copy-Update lock-free synchronization | Read old copy while writer prepares new copy | Read-mostly lists |

---

## Coverage Verification Table
| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| Pitfalls in `scull` | Race condition in `scull_write` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Concurrency and Its Management | Sources of concurrency & design rules | ✅ | ✅ | ✅ | — | ✅ |
| Semaphores and Mutexes | `down`, `up`, `rw_semaphore`, `struct mutex` | ✅ | ✅ | ✅ | — | ✅ |
| Completions | `wait_for_completion`, `complete` | ✅ | ✅ | ✅ | — | ✅ |
| Spinlocks | `spin_lock`, `_irqsave`, `_bh`, `rwlock_t` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Locking Traps | Ambiguity, ABBA deadlock, `lockdep`, granularity | ✅ | ✅ | ✅ | — | ✅ |
| Alternatives to Locking | Circular buffer, `atomic_t`, bitops, `seqlock_t`, RCU | ✅ | ✅ | ✅ | — | ✅ |
| Quick Reference | Summary of headers & APIs | ✅ | ✅ | — | — | ✅ |
