# Chapter 10 Practice Exercises — Interrupt Handling

## Conceptual Questions
1. Why does `short` only generate interrupts when binary data with bit 7 set (`>= 0x80`) is written to `/dev/short0`, and not when plain ASCII text is written?
2. Explain why `local_irq_save(flags)` is preferred over `local_irq_disable()` in helper functions.
3. Why does `shortp_write` only wake up `shortp_out_queue` when free space exceeds `SP_MIN_SPACE` instead of waking it on every single byte?

## Code-Based Questions
4. **Spot the Bugs:** Identify all bugs in the following interrupt handler and registration code:
```c
static irqreturn_t my_isr(int irq, void *dev_id)
{
    struct my_dev *dev = dev_id;
    char *buf = kmalloc(128, GFP_KERNEL);
    if (!buf)
        return IRQ_NONE;
    copy_to_user(dev->user_buf, buf, 128);
    kfree(buf);
    return IRQ_HANDLED;
}

int my_open(struct inode *inode, struct file *filp)
{
    return request_irq(my_irq, my_isr, IRQF_SHARED, "my_dev", NULL);
}
```

5. **Write a Tasklet Bottom Half:** Write the minimal C code to declare a tasklet `my_tasklet` with handler `my_bh_func` and schedule it from `my_top_half`.

## Debugging Exercises
6. **System Hang:** Your driver calls `spin_lock_irqsave(&dev->lock, flags)` in `write()`, and then calls `disable_irq(dev->irq)` while still holding `dev->lock`. Meanwhile, an interrupt arrives on another CPU and `my_isr()` tries to acquire `dev->lock`. What happens, and how do you fix it?
7. **Missing IRQ in `/proc/interrupts`:** You loaded your driver module, and `request_irq()` is called inside `my_open()`. You run `cat /proc/interrupts` right after `insmod` and don't see your device. Is this a bug? How can you verify if the IRQ was used previously?

## Practical Linux Exercises
8. Run `cat /proc/interrupts` on your Linux machine and identify:
   - Which IRQ has the highest count?
   - Which IRQs are shared by multiple devices?
   - Which CPU handles most of the interrupts?
9. Run `cat /proc/stat | grep ^intr` and compare the total interrupt count with the sum of `/proc/interrupts`.

## Scenario-Based Questions
10. You are designing an interrupt-driven UART (serial) receiver. Bytes arrive one at a time via IRQ, and a userspace process reads them via `read()`. Sketch the data flow (producer, consumer, buffer, locking, and wait queue) to ensure no bytes are lost and `read()` blocks cleanly when no data is available.

---

## Solutions and Explanations

1. **ASCII vs. Binary on Parallel Port:** Standard ASCII characters are 7-bit (`0x00`–`0x7F`), so bit 7 (pin 9) is always `0`. Since pin 9 is jumpered to pin 10 (`ACK`), pin 10 never transitions from low to high, so no interrupt is generated.
2. **`local_irq_save` vs. `local_irq_disable`:** `local_irq_disable()` unconditionally disables interrupts and `local_irq_enable()` unconditionally enables them. If a caller already had interrupts disabled, `local_irq_enable()` would prematurely re-enable them. `local_irq_save(flags)` / `local_irq_restore(flags)` preserves and restores the exact prior state.
3. **`SP_MIN_SPACE` Wakeup Threshold:** Waking a sleeping process, scheduling it, and putting it back to sleep after copying 1 byte is expensive. Waiting until `SP_MIN_SPACE` bytes are free amortizes the context-switch cost over a larger data transfer.
4. **Bugs in Question 4:**
   - `kmalloc(128, GFP_KERNEL)` can sleep—must use `GFP_ATOMIC` in interrupt context.
   - `copy_to_user()` is illegal in interrupt context (no process address space, can page-fault/sleep).
   - `request_irq(..., IRQF_SHARED, "my_dev", NULL)` passes `NULL` for `dev_id`, which is forbidden for shared interrupts (must be a unique non-`NULL` pointer).
   - `my_isr` does not check if its device actually interrupted before returning `IRQ_HANDLED` (required for `IRQF_SHARED`).
5. **Tasklet Example:**
```c
void my_bh_func(unsigned long data) { /* atomic bottom-half work */ }
DECLARE_TASKLET(my_tasklet, my_bh_func, 0);

irqreturn_t my_top_half(int irq, void *dev_id)
{
    tasklet_schedule(&my_tasklet);
    return IRQ_HANDLED;
}
```
6. **Deadlock Fix:** `disable_irq()` waits for any running `my_isr()` to finish, while `my_isr()` is spinning on `dev->lock` held by `write()`. **Fix:** Release `dev->lock` before calling `disable_irq()`, or use `disable_irq_nosync()`.
7. **Missing IRQ in `/proc/interrupts`:** Not a bug! `/proc/interrupts` only lists IRQs with *currently* registered handlers. Since `request_irq()` is in `my_open()`, it won't appear until a process opens the device. Check `/proc/stat` (`intr` line) for historical counts.
8. **Practical `/proc/interrupts`:** Observe per-CPU columns (`CPU0`, `CPU1`, ...), comma-separated driver names on shared lines, and timer/NVMe/network IRQs having the highest counts.
9. **Practical `/proc/stat`:** The first number after `intr` is the total interrupts across all CPUs since boot, followed by per-IRQ totals.
10. **UART Receiver Design:**
    - **Producer (ISR):** Reads byte from UART RX register, writes to circular buffer under `spin_lock_irqsave`, advances `head`, calls `wake_up_interruptible(&rx_queue)`.
    - **Consumer (`read()`):** If `head == tail`, sleeps via `wait_event_interruptible(rx_queue, head != tail)`. Copies data from circular buffer to userspace (`copy_to_user`) and advances `tail`.
