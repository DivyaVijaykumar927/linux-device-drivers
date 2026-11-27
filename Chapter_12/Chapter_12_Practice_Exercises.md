# Chapter 12 Practice Exercises — PCI Drivers

## Conceptual Questions
1. Explain why PCI devices do not respond to memory or I/O transactions immediately after power-on. What *do* they respond to?
2. How many PCI functions can exist in a single PCI domain? Show the math using Bus, Device, and Function bit widths.
3. Why are PCI configuration registers `0x00`–`0x3F` standardized, while `0x40`–`0xFF` are device-dependent?
4. Compare **ISA** and **PCI** across: (a) geographical addressing, (b) interrupt sharing, and (c) I/O port decoding.

## Code-Based Questions
5. Write a `struct pci_device_id` table that matches:
   - Vendor `0x1234`, Device `0x5678` (any subsystem).
   - Any device belonging to PCI class `PCI_CLASS_NETWORK_ETHERNET << 8` (mask `0xFFFF00`).
   - Don't forget `MODULE_DEVICE_TABLE`.
6. Write a minimal `probe()` function that:
   - Calls `pci_enable_device()`
   - Calls `pci_request_regions()`
   - Checks if BAR 0 is `IORESOURCE_MEM`
   - Maps BAR 0 with `ioremap()`
   - Properly cleans up on error.

## Debugging Exercises
7. **Spot the Bug:**
   ```c
   void my_remove(struct pci_dev *dev) {
       pci_disable_device(dev);
       iounmap(my_priv->mmio_base);
       pci_release_regions(dev);
   }
   ```
   What is wrong with the ordering, and what else is missing if `pci_enable_msi()` was called in `probe()`?
8. **Spot the Bug:**
   ```c
   unsigned long len = pci_resource_end(dev, 0) - pci_resource_start(dev, 0);
   ```
   Why is `len` off by 1?

## Practical Linux Exercises
9. Run `lspci -vv` on your Linux machine and locate:
   - A device's BDF address
   - Its `Vendor` and `Device` IDs
   - Its `Region 0` (BAR 0) address, size, and whether it is `prefetchable` or `non-prefetchable`
   - Its `Interrupt: pin ... routed to IRQ ...`.
10. Inspect `/sys/bus/pci/devices/` for one device and read its `vendor`, `device`, `irq`, and `resource` files.

---

## Solutions and Explanations
1. **Power-on state:** At power-on, a PCI device has no BARs assigned and decoding is disabled in `PCI_COMMAND`. It responds **only** to **Configuration Space** transactions until firmware/kernel configures its BARs and enables it.
2. **Math:** $2^8 \text{ buses} \times 2^5 \text{ devices} \times 2^3 \text{ functions} = 256 \times 32 \times 8 = 65,536$ functions per domain.
3. **Standardized header:** The first 64 bytes (`0x00`–`0x3F`) allow the OS/firmware to identify any device, assign BARs, and route interrupts generically without needing a device-specific driver first.
4. **ISA vs PCI:** ISA lacked geographical addressing (used jumpers/PnP CSNs), used edge-triggered IRQs (poor sharing), and old cards only decoded 10 address lines (1024 ports). PCI has geographical addressing, level-triggered shareable IRQs (plus MSI), and 32-bit I/O + 32/64-bit MMIO.
5. **ID Table:**
   ```c
   static const struct pci_device_id my_ids[] = {
       { PCI_DEVICE(0x1234, 0x5678) },
       { PCI_DEVICE_CLASS(PCI_CLASS_NETWORK_ETHERNET << 8, 0xFFFF00) },
       { 0, }
   };
   MODULE_DEVICE_TABLE(pci, my_ids);
   ```
6. **Minimal `probe()`:**
   ```c
   static int my_probe(struct pci_dev *dev, const struct pci_device_id *id)
   {
       int err;
       resource_size_t start, len;
       void __iomem *base;

       err = pci_enable_device(dev);
       if (err)
           return err;

       err = pci_request_regions(dev, "my_drv");
       if (err)
           goto err_disable;

       if (!(pci_resource_flags(dev, 0) & IORESOURCE_MEM)) {
           err = -ENODEV;
           goto err_release;
       }

       start = pci_resource_start(dev, 0);
       len   = pci_resource_len(dev, 0);
       base  = ioremap(start, len);
       if (!base) {
           err = -ENOMEM;
           goto err_release;
       }
       /* Store base in dev_set_drvdata(dev, priv) */
       return 0;

   err_release:
       pci_release_regions(dev);
   err_disable:
       pci_disable_device(dev);
       return err;
   }
   ```
7. **Bug in `remove()`:** `pci_disable_device(dev)` should be called **last** (after `iounmap()` and `pci_release_regions()`). Also, `pci_disable_msi(dev)` must be called before `pci_disable_device(dev)` if MSI was enabled.
8. **Off-by-one:** `pci_resource_end()` returns the **last usable byte**, not the end+1. Use `pci_resource_len(dev, 0)` or `(end - start + 1)`.
