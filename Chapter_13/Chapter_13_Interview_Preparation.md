# Chapter 13 Interview Preparation — USB Drivers

## Beginner Questions

### 1. What is the difference between a USB host driver and a USB gadget driver in Linux?
**Answer:**
- **USB Host Driver:** Runs on the USB host (e.g., a PC) and controls external USB peripherals plugged into it (e.g., `usb-storage`, `usbhid`).
- **USB Gadget Driver:** Runs *inside* an embedded Linux device (e.g., a smartphone or Raspberry Pi in device mode) and controls how that device presents itself to a host computer.

### 2. What are the four types of USB endpoints, and when is each used?
**Answer:**
1. **Control:** Bidirectional (Endpoint 0), guaranteed delivery and reserved bandwidth. Used for enumeration, configuration, and small control commands.
2. **Interrupt:** Unidirectional, periodic polling (`bInterval`), guaranteed delivery and reserved bandwidth. Used for mice, keyboards, and small status updates.
3. **Bulk:** Unidirectional, asynchronous, guaranteed delivery (retried on error), no reserved bandwidth. Used for large, lossless transfers (printers, flash drives, network).
4. **Isochronous:** Unidirectional, periodic, reserved bandwidth, **no guaranteed delivery** (no retries). Used for real-time audio/video streaming.

### 3. Why does a Linux USB driver bind to a `struct usb_interface` instead of a `struct usb_device`?
**Answer:**
A single physical USB device can expose multiple independent logical functions (interfaces), such as a USB speaker having an audio interface and a HID volume-button interface. Binding per-interface allows separate, specialized drivers to manage each function independently.

---

## Intermediate Questions

### 4. Explain the `sysfs` naming convention `2-1:1.0`.
**Answer:**
The format is `root_hub-hub_port:config.interface`.
- `2`: Root hub 2 (`usb2`).
- `1`: Port 1 on that root hub.
- `1`: Configuration number 1.
- `0`: Interface number 0.

### 5. What is a URB (`struct urb`), and why must it never be allocated statically or on the stack?
**Answer:**
A **URB (USB Request Block)** is the asynchronous data structure used to send/receive data to/from a USB endpoint. It must be allocated dynamically via `usb_alloc_urb()` because the USB core maintains an **internal reference count** on `struct urb` and automatically frees it when the last user releases it. Static or stack allocation would break reference counting and cause memory corruption.

### 6. What context does a URB completion handler run in, and what restrictions apply?
**Answer:**
The completion handler (`urb->complete`) runs in **interrupt context**. Therefore:
- It **cannot sleep** (no `msleep()`, no `mutex_lock()`, no `copy_to_user()`).
- If it resubmits a URB (e.g., for streaming), it must pass `GFP_ATOMIC` to `usb_submit_urb()`.

---

## Advanced Questions

### 7. Compare `usb_kill_urb()` and `usb_unlink_urb()`.
**Answer:**
- `usb_kill_urb(urb)`: **Synchronous**. It stops the URB and **sleeps** until the URB is completely finished and its completion handler has returned. Safe to call in `disconnect()`, **not** safe in interrupt context or while holding a spinlock.
- `usb_unlink_urb(urb)`: **Asynchronous** (when `URB_ASYNC_UNLINK` is set). It initiates cancellation and returns immediately without waiting. Safe in interrupt context or with a spinlock held, but harder to synchronize.

### 8. What are the pitfalls of using `usb_bulk_msg()` and `usb_control_msg()`?
**Answer:**
1. They are **blocking (sleeping)** calls, so they cannot be used in interrupt context or while holding a spinlock.
2. They **cannot be canceled** by `usb_kill_urb()`. Your `disconnect()` routine must wait for them to complete or time out before freeing device structures.
3. They have higher overhead per transfer than pre-allocated streaming URBs.

---

## Scenario-Based Questions

### 9. Scenario: Your USB driver's `write()` function allocates a buffer on the stack (`char buf[64];`) and passes it to `usb_fill_bulk_urb()`. What happens?
**Answer:**
This is a bug. USB host controllers use **DMA (Direct Memory Access)** to read/write `transfer_buffer`. Stack memory is not guaranteed to be DMA-capable (and may be unmapped or overwritten if the function returns before the async URB completes). The buffer **must** be allocated with `kmalloc(..., GFP_KERNEL)` or `usb_alloc_coherent()`.

### 10. Scenario: A user unplugs a USB device while your driver has an active `read()` or `open()` in progress. How do you prevent a kernel panic?
**Answer:**
1. Use `kref` reference counting on your private device structure (`kref_get()` on `open()`, `kref_put()` on `release()` and `disconnect()`), freeing the struct only when the count hits 0.
2. Synchronize `open()` and `disconnect()` with a `struct mutex` (replacing the obsolete `lock_kernel()` BKL from LDD3).
3. In `disconnect()`, call `usb_set_intfdata(interface, NULL)` and `usb_deregister_dev()`, and cancel any active URBs (or let USB core cancel them).

---

## Common Misconceptions to Avoid
- **Misconception:** "Interrupt endpoints mean the USB device can interrupt the CPU whenever it wants."
  - **Reality:** USB is host-polled. The host controller polls the interrupt endpoint at `bInterval`.
- **Misconception:** "URB `status` can be checked right after `usb_submit_urb()` returns 0."
  - **Reality:** `usb_submit_urb()` is asynchronous; `urb->status` is only valid inside the `complete()` callback.

## Key Points Interviewers Test
- USB hierarchy: Device → Configuration → Interface → Endpoint.
- URB lifecycle and interrupt-context rules (`GFP_ATOMIC`).
- `usb_kill_urb()` vs `usb_unlink_urb()`.
- Synchronous (`usb_bulk_msg`) vs Asynchronous (`usb_submit_urb`) trade-offs.
