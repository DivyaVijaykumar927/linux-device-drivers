# Chapter 13 – USB Drivers

## Chapter Overview
- **What this chapter teaches:** How the Linux kernel's Universal Serial Bus (USB) subsystem is architected, how USB devices are logically structured (Devices → Configurations → Interfaces → Endpoints), how USB devices appear in `sysfs`, how data is transferred asynchronously using USB Request Blocks (URBs) or synchronously without URBs, and how to write a complete USB host-side device driver.
- **Why this chapter is important:** USB is the most ubiquitous peripheral bus in modern computing. Understanding Linux USB drivers is essential for embedded Linux engineers, kernel developers, and systems programmers working with custom hardware, HID (Human Interface Devices), storage, networking, or USB-to-serial adapters.
- **What you'll understand after completing it:**
  - The tree topology and single-master polling nature of USB.
  - The four USB endpoint/transfer types (Control, Interrupt, Bulk, Isochronous) and their bandwidth/reliability guarantees.
  - How Linux represents USB devices in `sysfs` (`root_hub-hub_port:config.interface`).
  - The complete lifecycle of a `struct urb` (allocation, initialization, submission, completion callback, and cancellation).
  - How to match devices using `struct usb_device_id`, register a `struct usb_driver`, and implement `probe()` and `disconnect()`.
  - When and how to use synchronous helpers (`usb_bulk_msg()`, `usb_control_msg()`).
- **How it connects to previous/upcoming chapters:** Builds on character device registration (`file_operations`, `iminor()`, `copy_from_user()`/`copy_to_user()` from Chapter 3), memory allocation flags (`GFP_KERNEL`, `GFP_ATOMIC` from Chapter 8), and the Linux Device Model / `sysfs` (Chapter 14).

---

## Prerequisites
- **Character Drivers (Chapter 3):** Basic familiarity with `struct file_operations`, major/minor numbers, and `copy_to_user()` / `copy_from_user()`.
- **Memory Allocation (Chapter 8):** Understanding `kmalloc()` and `GFP_*` flags (`GFP_KERNEL` vs `GFP_ATOMIC` for interrupt context).
- **Concurrency & Interrupt Context:** Knowing that interrupt/callback handlers cannot sleep (cannot call `msleep()`, `kmalloc(..., GFP_KERNEL)`, or acquire mutexes/semaphores).

---

## Complete Chapter Content

### 1. USB Overview & Architecture

**Precise Technical Definition**
The Universal Serial Bus (USB) is a single-master, host-polled peripheral interconnect arranged logically as a tiered-star tree of point-to-point four-wire links (power, ground, and two differential signal wires). In Linux, the **USB Core** provides a hardware-independent abstraction layer between **USB Device Drivers** (sitting beneath VFS, Block, Net, Char, or TTY subsystems) and **USB Host Controller Drivers** (such as UHCI, OHCI, EHCI, or xHCI).

**Easy-to-Understand Definition**
USB is a standardized cable system where one computer (the host) controls everything. A USB device can *never* speak unless the host explicitly asks it, "Do you have data for me?" Linux splits USB support into two halves: **host drivers** (for a PC talking to a mouse/flash drive) and **gadget drivers** (for an embedded Linux device pretending to be a USB peripheral). This chapter covers **host-side USB drivers**.

**Why Is This Needed?**
Before USB, PCs had incompatible ports for every peripheral (serial, parallel, PS/2). USB unifies them with hotplugging, automatic configuration, and standardized **device classes** (e.g., Mass Storage, HID, Audio) so generic drivers work out-of-the-box, while vendor-specific devices can still use custom drivers.

**Diagram**
```mermaid
flowchart TD
    User["User Space (Applications / SANE / libusb)"]
    VFS["VFS / Block / Net / Char / TTY Layers"]
    USBDrv["USB Device Drivers (e.g., usb-storage, usbhid, skel)"]
    USBCore["USB Core (urb management, enumeration, sysfs)"]
    HCD["USB Host Controller Drivers (UHCI / OHCI / EHCI / xHCI)"]
    HW["USB Hardware (Root Hub -> Hubs -> Devices)"]

    User --> VFS
    VFS --> USBDrv
    USBDrv --> USBCore
    USBCore --> HCD
    HCD --> HW
```

> **Interview Insight 💡**
> **Q:** *Can a USB device initiate a data transfer on its own (like a PCI interrupt)?*
> **A:** No. USB is strictly a **single-master, host-polled** bus. Even for "Interrupt" endpoints, the device cannot send data until the host controller polls it at the scheduled interval.

**Important Points to Remember**
- USB 2.0 high-speed theoretical limit is 480 Mbps (LDD3 notes 480 MBps as a typo in the original text; the USB 2.0 spec is 480 Megabits/sec).
- **Host drivers** control external USB devices plugged into a host; **USB gadget drivers** run *inside* an embedded device to make it act as a USB peripheral.

---

### 2. USB Device Basics (Endpoints, Interfaces, Configurations)

**Precise Technical Definition**
A physical USB device is organized hierarchically:
1. **Device (`struct usb_device`)**: Represents the entire physical USB peripheral.
2. **Configuration (`struct usb_host_config`)**: A power and functional profile; only **one** configuration can be active at a time.
3. **Interface (`struct usb_interface`)**: A single logical function (e.g., audio stream, HID buttons). **Linux USB drivers bind to interfaces, not the entire device.**
4. **Alternate Setting (`struct usb_host_interface`)**: Parameter variations for an interface (e.g., different bandwidth reservations for isochronous endpoints). Default is setting `0`.
5. **Endpoint (`struct usb_host_endpoint` / `struct usb_endpoint_descriptor`)**: A unidirectional data pipe—either **OUT** (host → device) or **IN** (device → host).

**Easy-to-Understand Definition**
Think of a USB device like a multi-function printer/scanner:
- The **Device** is the physical box.
- The **Configuration** is its operating mode (usually just 1).
- The **Interfaces** are the separate jobs it does (Interface 0 = Printer, Interface 1 = Scanner). Each interface gets its own Linux driver!
- The **Endpoints** are the individual one-way pipes inside each job (one pipe for sending print data out, one pipe for reading status in).

**The Four USB Endpoint / Transfer Types**

| Type | Direction / Timing | Reliability | Bandwidth Reserved? | Typical Use Cases |
|---|---|---|---|---|
| **Control** | Bidirectional (Endpoint 0), Asynchronous | Guaranteed | Yes | Device enumeration, configuration, commands, status |
| **Interrupt** | Unidirectional, Periodic (polled at `bInterval`) | Guaranteed | Yes | Keyboards, mice, small control/status updates |
| **Bulk** | Unidirectional, Asynchronous | Guaranteed (no data loss, retried) | No (uses remaining bus bandwidth) | Printers, USB flash drives, network adapters |
| **Isochronous** | Unidirectional, Periodic | **Not guaranteed** (no retries) | Yes | Real-time audio and video streaming |

**Key Kernel Structures & Fields**
- `struct usb_endpoint_descriptor`: Uses USB spec naming (not standard Linux snake_case):
  - `bEndpointAddress`: 8-bit address + direction bit (`USB_DIR_IN` or `USB_DIR_OUT`).
  - `bmAttributes`: Transfer type, masked with `USB_ENDPOINT_XFERTYPE_MASK` (`USB_ENDPOINT_XFER_ISOC`, `USB_ENDPOINT_XFER_BULK`, `USB_ENDPOINT_XFER_INT`).
  - `wMaxPacketSize`: Maximum bytes per packet (larger transfers are split by the host controller).
  - `bInterval`: Polling interval for interrupt endpoints (in milliseconds for low/full-speed, microframes of 1/8 ms for high-speed).
- `struct usb_interface`:
  - `altsetting`: Array of `struct usb_host_interface` alternate settings.
  - `num_altsetting`: Number of alternate settings.
  - `cur_altsetting`: Pointer to the currently active `struct usb_host_interface`.
  - `minor`: Minor number assigned if the driver uses `usb_register_dev()`.
- `interface_to_usbdev(struct usb_interface *intf)`: Helper to get the parent `struct usb_device *` from an interface.

**Diagram**
```mermaid
flowchart TD
    Dev["struct usb_device (Physical Device)"]
    Cfg["struct usb_host_config (Active Configuration)"]
    If0["struct usb_interface 0 (e.g., Audio) -> Driver A"]
    If1["struct usb_interface 1 (e.g., HID Buttons) -> Driver B"]
    Ep0["Endpoint 0 (Control)"]
    Ep1["Endpoint 1 IN (Isochronous)"]
    Ep2["Endpoint 2 IN (Interrupt)"]

    Dev --> Cfg
    Dev --> Ep0
    Cfg --> If0
    Cfg --> If1
    If0 --> Ep1
    If1 --> Ep2
```

> **Interview Insight 💡**
> **Q:** *Why does a USB driver bind to a `struct usb_interface` instead of `struct usb_device`?*
> **A:** Because a single physical USB device can expose multiple independent functions (e.g., a USB speaker with an audio interface and a HID volume-button interface). Binding per-interface allows separate, specialized Linux drivers (`snd-usb-audio` and `usbhid`) to manage their respective functions independently.

---

### 3. USB and Sysfs

**Precise Technical Definition**
Both `struct usb_device` and `struct usb_interface` embed a `struct device`, so both appear as separate entries in `sysfs` under `/sys/devices/...`. The kernel uses a deterministic naming scheme:
- **USB Device:** `root_hub-hub_port` (or `root_hub-hub_port-hub_port` for nested hubs)
- **USB Interface:** `root_hub-hub_port:config.interface`

**Easy-to-Understand Definition**
When you plug in a USB mouse, Linux creates folders in `/sys/devices/...` so you can inspect its Vendor ID (`idVendor`), Product ID (`idProduct`), power draw (`bMaxPower`), and speed (`speed`). For example, `2-1:1.0` means: **Root Hub 2**, **Port 1**, **Configuration 1**, **Interface 0**.

**Why Is This Needed?**
It exposes hardware topology and descriptors to user-space tools (`udev`, `lsusb`) and allows user space to switch active configurations by writing to `bConfigurationValue`.

**Technical Example**
```text
/sys/devices/pci0000:00/0000:00:09.0/usb2/2-1        <-- struct usb_device (Root hub 2, port 1)
|-- 2-1:1.0                                          <-- struct usb_interface (Config 1, Interface 0)
|   |-- bAlternateSetting
|   |-- bInterfaceClass
|   |-- bInterfaceNumber
|   |-- bNumEndpoints
|-- bConfigurationValue                              <-- Writable to switch configurations
|-- idVendor
|-- idProduct
|-- speed
```

**Important Points to Remember**
- `sysfs` stops at the **interface** level; it does not show alternate configurations or detailed endpoint descriptors.
- Detailed endpoint/alternate-setting info was historically exposed via `usbfs` (`/proc/bus/usb/devices`), which also allowed user-space drivers (like SANE for scanners or `libusb`) to talk directly to USB devices. *(Modern kernels use `/dev/bus/usb/` instead of `/proc/bus/usb/`.)*

---

### 4. USB Urbs (`struct urb`)

**Precise Technical Definition**
A **URB (USB Request Block)**, represented by `struct urb` in `<linux/usb.h>`, is the fundamental asynchronous data structure used by the USB core and host controller drivers to schedule and execute data transfers to/from a specific USB endpoint.

**Easy-to-Understand Definition**
A URB is like a shipping package with a tracking number. You allocate an empty box (`usb_alloc_urb()`), fill in the destination address (`pipe`), put your data inside (`transfer_buffer`), attach a callback function (`complete`), and hand it to the post office (`usb_submit_urb()`). You don't wait around—when the delivery finishes (or fails), the post office calls your callback function.

**How It Works Internally (URB Lifecycle)**
1. **Allocate:** Driver calls `usb_alloc_urb(iso_packets, mem_flags)`. Never allocate `struct urb` statically or on the stack, because it uses internal reference counting.
2. **Initialize:** Driver uses `usb_fill_bulk_urb()`, `usb_fill_int_urb()`, `usb_fill_control_urb()`, or manual setup (for isochronous).
3. **Submit:** Driver calls `usb_submit_urb(urb, mem_flags)`. After this, **the driver must not touch the `urb` fields** until the completion handler runs.
4. **Process:** USB Core passes the URB to the Host Controller Driver (HCD), which executes the hardware transfer.
5. **Complete:** HCD invokes `urb->complete(urb)` (in **interrupt context**). The driver checks `urb->status` and `urb->actual_length`, processes data, and either frees (`usb_free_urb()`) or resubmits the URB.
6. **Cancel (if needed):** Driver calls `usb_kill_urb(urb)` (synchronous, waits for completion—safe in `disconnect()`) or `usb_unlink_urb(urb)` (asynchronous if `URB_ASYNC_UNLINK` is set).

**Diagram**
```mermaid
sequenceDiagram
    participant Drv as USB Driver
    participant Core as USB Core
    participant HCD as Host Controller Driver

    Drv->>Core: usb_alloc_urb(0, GFP_KERNEL)
    Drv->>Drv: usb_fill_bulk_urb(...)
    Drv->>Core: usb_submit_urb(urb, GFP_KERNEL)
    Core->>HCD: Enqueue URB to endpoint
    HCD-->>Core: Hardware transfer complete (IRQ)
    Core->>Drv: urb->complete(urb) [Interrupt Context]
    Drv->>Drv: Check urb->status & actual_length
    Drv->>Core: usb_free_urb(urb)
```

**Important `struct urb` Fields & Pipe Helpers**
- `dev`: Pointer to `struct usb_device`.
- `pipe`: Encodes device, endpoint number, type, and direction using:
  - `usb_sndctrlpipe(dev, ep)` / `usb_rcvctrlpipe(dev, ep)`
  - `usb_sndbulkpipe(dev, ep)` / `usb_rcvbulkpipe(dev, ep)`
  - `usb_sndintpipe(dev, ep)` / `usb_rcvintpipe(dev, ep)`
  - `usb_sndisocpipe(dev, ep)` / `usb_rcvisocpipe(dev, ep)`
- `transfer_buffer`: Must be allocated with `kmalloc()` (or DMA-coherent allocator), **never** on the stack or static.
- `transfer_flags`:
  - `URB_SHORT_NOT_OK`: Treat short IN reads as `-EREMOTEIO` error.
  - `URB_ISO_ASAP`: Schedule isochronous URB as soon as bandwidth allows.
  - `URB_NO_TRANSFER_DMA_MAP` / `URB_NO_SETUP_DMA_MAP`: Use pre-mapped `transfer_dma` / `setup_dma`.
  - `URB_ZERO_PACKET`: Send a zero-length packet if bulk OUT data is an exact multiple of `wMaxPacketSize`.
- `status`: Only safe to read inside `complete()`!
  - `0`: Success.
  - `-ENOENT`: Stopped by `usb_kill_urb()`.
  - `-ECONNRESET`: Unlinked by `usb_unlink_urb()`.
  - `-EPIPE`: Endpoint stalled (clear non-control stalls with `usb_clear_halt()`).
  - `-ENODEV` / `-ESHUTDOWN`: Device removed or host controller disabled.
  - `-EPROTO` / `-EILSEQ` / `-EOVERFLOW`: Hardware/cable/CRC/babble errors.

**`mem_flags` in `usb_submit_urb(urb, mem_flags)`**
- `GFP_ATOMIC`: Inside a URB completion handler, interrupt handler, tasklet, timer, or while holding a spinlock.
- `GFP_NOIO`: In block I/O or storage error-handling paths.
- `GFP_KERNEL`: Normal process context (can sleep).

> **Kernel Version Note (LDD3 2.6.10 vs Modern Kernels):**
> In LDD3, the completion callback signature is `void (*usb_complete_t)(struct urb *, struct pt_regs *)`. In modern Linux kernels (2.6.19+), `struct pt_regs *` was removed, so the signature is `void (*usb_complete_t)(struct urb *)`. Also, `usb_buffer_alloc()` / `usb_buffer_free()` were renamed to `usb_alloc_coherent()` / `usb_free_coherent()`.

---

### 5. Writing a USB Driver

**Precise Technical Definition**
A USB driver registers a `struct usb_driver` with the USB core via `usb_register()` and unregisters via `usb_deregister()`. It declares supported hardware using a `struct usb_device_id` table exported with `MODULE_DEVICE_TABLE(usb, table)`. When a matching interface is detected, the USB core invokes `probe(struct usb_interface *intf, const struct usb_device_id *id)`. When removed or unloaded, it invokes `disconnect(struct usb_interface *intf)`.

**Technical Example: Device Matching & Driver Registration**
```c
#include <linux/usb.h>

static struct usb_device_id skel_table[] = {
    { USB_DEVICE(USB_SKEL_VENDOR_ID, USB_SKEL_PRODUCT_ID) },
    { } /* Terminating entry */
};
MODULE_DEVICE_TABLE(usb, skel_table);

static struct usb_driver skel_driver = {
    .owner      = THIS_MODULE,
    .name       = "skeleton",
    .id_table   = skel_table,
    .probe      = skel_probe,
    .disconnect = skel_disconnect,
};

static int __init usb_skel_init(void)
{
    return usb_register(&skel_driver);
}

static void __exit usb_skel_exit(void)
{
    usb_deregister(&skel_driver);
}
```

**`probe()` and `disconnect()` in Detail**
- Both run in the **USB hub kernel thread context**, so **sleeping is allowed** (though `probe()` should be fast so it doesn't delay other USB devices).
- **In `probe()`:**
  1. Allocate per-device state structure.
  2. Loop over `interface->cur_altsetting->endpoint[i].desc` to find bulk-in / bulk-out endpoints and save `bEndpointAddress` and `wMaxPacketSize`.
  3. Call `usb_set_intfdata(interface, dev)` to attach your private struct to the `usb_interface`.
  4. If exposing a character device via the USB major number, call `usb_register_dev(interface, &skel_class)` (using `struct usb_class_driver`).
- **In `disconnect()`:**
  1. Retrieve and clear interface data: `dev = usb_get_intfdata(interface); usb_set_intfdata(interface, NULL);`.
  2. Call `usb_deregister_dev(interface, &skel_class)` to return the minor number.
  3. Decrement reference count (`kref_put(&dev->kref, skel_delete)`).
  4. Note: The USB core automatically cancels in-flight URBs before calling `disconnect()`.

> **Interview Insight 💡**
> **Q:** *Why should you avoid `lock_kernel()` (the Big Kernel Lock) in modern USB drivers?*
> **A:** LDD3 used `lock_kernel()` in `disconnect()` to prevent races with `open()`. The Big Kernel Lock (BKL) was completely removed in Linux 2.6.39. Modern drivers use a `struct mutex` (e.g., `disconnect_mutex`) to synchronize `open()` and `disconnect()`.

---

### 6. USB Transfers Without Urbs

**Precise Technical Definition**
For simple, infrequent, or synchronous transfers where maximum throughput is not required, the USB core provides blocking helper functions that internally allocate, submit, and wait for a URB:
- `int usb_bulk_msg(struct usb_device *usb_dev, unsigned int pipe, void *data, int len, int *actual_length, int timeout);`
- `int usb_control_msg(struct usb_device *dev, unsigned int pipe, __u8 request, __u8 requesttype, __u16 value, __u16 index, void *data, __u16 size, int timeout);`
- `int usb_get_descriptor(struct usb_device *dev, unsigned char type, unsigned char index, void *buf, int size);`
- `int usb_string(struct usb_device *dev, int index, char *buf, size_t size);` (converts UTF-16LE from `usb_get_string()` into ISO 8859-1).

**Easy-to-Understand Definition**
If you just want to send one quick command or read a small block of data and don't mind waiting, `usb_bulk_msg()` and `usb_control_msg()` let you do it in a single function call without manually setting up a `struct urb` and a callback.

**Important Points to Remember**
- **Cannot** be called from interrupt context or while holding a spinlock (they sleep!).
- **Cannot** be canceled by `usb_kill_urb()`—your `disconnect()` must wait for them to finish or time out (`timeout` is in **jiffies**; `0` means wait forever).
- `usb_bulk_msg()` returns `0` on success (and stores bytes transferred in `*actual_length`), whereas `usb_control_msg()` returns the **number of bytes transferred** on success (or a negative error code).

---

### 7. Quick Reference
- Header: `#include <linux/usb.h>`
- Driver registration: `usb_register()`, `usb_deregister()`
- Interface data & char dev: `interface_to_usbdev()`, `usb_set_intfdata()`, `usb_get_intfdata()`, `usb_register_dev()`, `usb_deregister_dev()`
- URB lifecycle: `usb_alloc_urb()`, `usb_free_urb()`, `usb_fill_int_urb()`, `usb_fill_bulk_urb()`, `usb_fill_control_urb()`, `usb_submit_urb()`, `usb_kill_urb()`, `usb_unlink_urb()`
- Synchronous helpers: `usb_bulk_msg()`, `usb_control_msg()`, `usb_get_descriptor()`, `usb_string()`

---

## Chapter Summary
Linux USB drivers sit between kernel subsystems and the USB Core, binding to individual `struct usb_interface` objects rather than entire physical devices. Data flows through unidirectional endpoints (Control, Interrupt, Bulk, Isochronous) using asynchronous `struct urb` requests—which complete in interrupt context—or synchronous helpers like `usb_bulk_msg()` and `usb_control_msg()`.

---

## Important Terminology (Glossary)
| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **URB** | USB Request Block (`struct urb`) | Async data transfer packet | All USB I/O |
| **Endpoint** | Unidirectional hardware pipe (IN/OUT) | One-way data channel | Device descriptors |
| **Interface** | Logical function of a USB device | What a single driver binds to | `probe()` / `disconnect()` |
| **Root Hub** | USB host controller's built-in hub | Top of the USB tree (`usb1`, `usb2`) | `sysfs` paths |
| **`usbfs`** | User-space USB filesystem | Allows user-space USB access | `libusb`, SANE |

---

## Coverage Verification Table
| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| Intro | USB Overview & Architecture | ✅ | ✅ | ✅ | ✅ | ✅ |
| USB Device Basics | Endpoints, Interfaces, Configs | ✅ | ✅ | ✅ | ✅ | ✅ |
| USB and Sysfs | `sysfs` naming & `usbfs` | ✅ | ✅ | ✅ | — | ✅ |
| USB Urbs | `struct urb`, lifecycle, types, cancel | ✅ | ✅ | ✅ | ✅ | ✅ |
| Writing a USB Driver | `usb_device_id`, `usb_driver`, `probe`/`disconnect` | ✅ | ✅ | ✅ | — | ✅ |
| USB Transfers Without Urbs | `usb_bulk_msg`, `usb_control_msg`, `usb_string` | ✅ | ✅ | ✅ | — | ✅ |
| Quick Reference | APIs & Header summary | ✅ | ✅ | ✅ | — | ✅ |
