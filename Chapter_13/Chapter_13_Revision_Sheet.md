# Chapter 13 Quick Revision Sheet — USB Drivers

## Key Definitions (One-Liners)
- **USB Core:** Kernel subsystem abstracting USB hardware controllers for USB device drivers.
- **Endpoint:** Unidirectional USB data pipe (IN = device→host, OUT = host→device).
- **Interface:** Logical function of a USB device; **what a Linux USB driver binds to**.
- **URB (`struct urb`):** USB Request Block; asynchronous data transfer packet.

## Important APIs
- `usb_register(&drv)` / `usb_deregister(&drv)` — Register/unregister `struct usb_driver`.
- `usb_alloc_urb(iso_pkts, mem_flags)` / `usb_free_urb(urb)` — Allocate/free a URB.
- `usb_fill_bulk_urb(urb, dev, pipe, buf, len, complete, ctx)` — Initialize a bulk URB.
- `usb_fill_int_urb(..., interval)` — Initialize an interrupt URB.
- `usb_fill_control_urb(urb, dev, pipe, setup, buf, len, complete, ctx)` — Initialize a control URB.
- `usb_submit_urb(urb, mem_flags)` — Submit URB asynchronously (`0` on success).
- `usb_kill_urb(urb)` — Synchronously cancel URB (sleeps; use in `disconnect()`).
- `usb_unlink_urb(urb)` — Asynchronously cancel URB (requires `URB_ASYNC_UNLINK`).
- `usb_bulk_msg(...)` / `usb_control_msg(...)` — Blocking (sleeping) transfers without URBs.
- `usb_set_intfdata(intf, data)` / `usb_get_intfdata(intf)` — Store/retrieve driver private data.
- `usb_register_dev(intf, &class_drv)` / `usb_deregister_dev(...)` — Allocate/free USB minor number.

## Important Data Structures
- `struct usb_driver`: `owner`, `name`, `id_table`, `probe`, `disconnect`.
- `struct usb_device_id`: `USB_DEVICE(vid, pid)`, `MODULE_DEVICE_TABLE(usb, table)`.
- `struct usb_interface`: `cur_altsetting`, `altsetting`, `num_altsetting`, `minor`.
- `struct usb_endpoint_descriptor`: `bEndpointAddress`, `bmAttributes`, `wMaxPacketSize`, `bInterval`.
- `struct urb`: `dev`, `pipe`, `transfer_buffer`, `transfer_buffer_length`, `complete`, `context`, `status`, `actual_length`.

## Important Workflows
1. **Driver Init:** `usb_register()` → USB Core matches `id_table` → calls `probe()`.
2. **URB Transfer:** `usb_alloc_urb()` → `usb_fill_*_urb()` → `usb_submit_urb()` → `complete()` (IRQ context) → `usb_free_urb()`.
3. **Disconnect:** USB Core cancels URBs → `disconnect()` → `usb_set_intfdata(intf, NULL)` → `usb_deregister_dev()` → `kref_put()`.

## Chapter at a Glance
```mermaid
flowchart LR
    Dev["USB Device"] --> Cfg["Configuration"] --> Intf["Interface (Driver binds here)"] --> Ep["Endpoints (Ctrl/Int/Bulk/Iso)"]
    Intf --> URB["struct urb (Async)"]
    Intf --> Sync["usb_bulk_msg / usb_control_msg (Sync)"]
```
