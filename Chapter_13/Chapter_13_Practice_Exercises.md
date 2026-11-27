# Chapter 13 Practice Exercises — USB Drivers

## Conceptual Questions
1. Why can't a USB device send data to the host without being asked first?
2. Which USB endpoint type would you choose for:
   - (a) A USB microphone
   - (b) A USB flash drive
   - (c) A USB mouse
   - (d) Configuring a device at plug-in time
3. What does `usb_set_intfdata()` do, and why is it preferred over a global static array of device pointers?

## Code-Based Questions
4. Write a `struct usb_device_id` table that matches Vendor ID `0x1234` and Product ID `0x5678`, and export it for hotplugging.
5. Spot the bug in the following URB submission inside a completion callback:
```c
static void my_callback(struct urb *urb)
{
    if (urb->status == 0) {
        usb_submit_urb(urb, GFP_KERNEL);
    }
}
```

## Debugging Exercises
6. Your driver's `probe()` function fails to find the bulk-in endpoint even though `lsusb -v` shows one. What bitmasks should you check in `endpoint->bEndpointAddress` and `endpoint->bmAttributes`?
7. After calling `usb_submit_urb()`, your driver immediately reads `urb->actual_length` and gets `0`. Why?

## Practical Linux Exercises
8. Run `lsusb` and `lsusb -t` on a Linux machine to inspect your USB root hubs, ports, interfaces, and bound drivers.
9. Explore `/sys/bus/usb/devices/` and identify a device's `idVendor`, `idProduct`, and `bConfigurationValue`.

---

## Solutions and Explanations
1. **Host-polled bus:** USB is a single-master bus; the host controller schedules all bus traffic and polls devices.
2. **(a)** Isochronous, **(b)** Bulk, **(c)** Interrupt, **(d)** Control (Endpoint 0).
3. **`usb_set_intfdata()`** attaches your private per-device struct to `struct usb_interface`, allowing an unlimited number of devices without a fixed-size global array.
4. **Device ID table:**
```c
static struct usb_device_id my_table[] = {
    { USB_DEVICE(0x1234, 0x5678) },
    { }
};
MODULE_DEVICE_TABLE(usb, my_table);
```
5. **Bug:** `my_callback()` runs in **interrupt context** and cannot sleep. It must use `GFP_ATOMIC` instead of `GFP_KERNEL`.
6. **Bitmasks:** Check `(endpoint->bEndpointAddress & USB_DIR_IN)` and `((endpoint->bmAttributes & USB_ENDPOINT_XFERTYPE_MASK) == USB_ENDPOINT_XFER_BULK)`.
7. **Async execution:** `usb_submit_urb()` returns immediately after queuing the URB; `actual_length` is only populated when the `complete()` callback is invoked.
