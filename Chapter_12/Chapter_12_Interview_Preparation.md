# Chapter 12 Interview Preparation — PCI Drivers

## Beginner Questions

### 1. What is PCI, and why did it replace ISA?
**Answer:**
**PCI (Peripheral Component Interconnect)** is a high-speed, platform-independent peripheral bus standard. It replaced **ISA (Industry Standard Architecture)** because:
1. **Performance:** PCI offered 33/66/133 MHz clocks and 32/64-bit data buses (later evolving into serial PCIe), whereas ISA was slow and limited to 8/16 bits.
2. **Platform Independence:** ISA was tied to x86; PCI works across x86, ARM, PowerPC, SPARC, etc.
3. **Jumperless Autodetection:** PCI introduced a **Configuration Space** with **geographical addressing**, eliminating manual jumpers and risky I/O port probing.

### 2. What is BDF addressing in PCI?
**Answer:**
**BDF** stands for **Bus, Device, Function**. Together with a 16-bit **Domain**, it uniquely identifies every PCI function in `Domain:Bus:Device.Function` format (e.g., `0000:00:14.0`):
- **Domain:** 16 bits (allows >256 buses).
- **Bus:** 8 bits (up to 256 buses per domain).
- **Device:** 5 bits (up to 32 devices per bus).
- **Function:** 3 bits (up to 8 functions per multifunction device).

### 3. What is `MODULE_DEVICE_TABLE(pci, ...)` used for?
**Answer:**
It exports the driver's `struct pci_device_id` array to userspace. During kernel/module builds, `depmod` extracts this table into `modules.pcimap` / `modules.alias` so that `udev`/hotplug can automatically load the correct driver module when a matching PCI device is detected.

---

## Intermediate Questions

### 4. Walk through the lifecycle of a PCI driver's `probe()` function.
**Answer:**
1. **`pci_enable_device(dev)`:** Wakes the device and enables I/O/memory decoding and IRQ routing.
2. **`pci_request_regions(dev, DRV_NAME)`:** Claims all I/O and memory BARs so no other driver can use them.
3. **Inspect & Map BARs:** Use `pci_resource_start(dev, bar)`, `pci_resource_len(dev, bar)`, and `pci_resource_flags(dev, bar)` to check `IORESOURCE_MEM` vs `IORESOURCE_IO`, then map MMIO with `ioremap()` (or `pci_iomap()`).
4. **Configure DMA / Bus Mastering:** Call `pci_set_master(dev)` and set DMA mask if needed.
5. **Register Interrupts:** Use `pci_enable_msi(dev)` (or `pci_alloc_irq_vectors()`) and `request_irq()`.
6. **Register Subsystem Interface:** Register char/net/block device.

### 5. What is a BAR (Base Address Register), and how does a 64-bit BAR work?
**Answer:**
A **BAR** is a 32-bit configuration register (`PCI_BASE_ADDRESS_0` through `PCI_BASE_ADDRESS_5`) that tells the system the size and assigned physical address of a device's memory or I/O region.
- Each PCI function has up to **6** 32-bit BARs.
- A **64-bit memory region** consumes **two consecutive 32-bit BARs** (low 32 bits in BAR *n*, high 32 bits in BAR *n+1*).

### 6. Why must `pci_register_driver()` return 0 even if no matching devices are present?
**Answer:**
1. **Hotplugging / CardBus:** A PCI/CardBus device may be plugged in *after* the driver is loaded.
2. **Dynamic IDs (`new_id`):** Users can write a new Vendor/Device ID to `/sys/bus/pci/drivers/<name>/new_id` at runtime to bind the driver to a previously unknown device.

---

## Advanced Questions

### 7. What is the difference between prefetchable and non-prefetchable PCI memory?
**Answer:**
- **Prefetchable (`IORESOURCE_PREFETCH`):** Reads have no side effects (e.g., video framebuffer RAM). The CPU and bridges may cache, prefetch, and combine writes.
- **Non-prefetchable:** Reads/writes have hardware side effects (e.g., device control/status registers, FIFOs). Caching and speculative reads are forbidden.

### 8. Why is PCI Configuration Space little-endian, and how does Linux handle it?
**Answer:**
PCI was designed with a PC (x86) bias, so all multi-byte configuration registers are **little-endian**. On big-endian CPUs (e.g., PowerPC, SPARC), `pci_read_config_word()` and `pci_read_config_dword()` automatically byte-swap values between little-endian and host-endian.

### 9. How does MSI differ from legacy PCI INTx interrupts?
**Answer:**
- **Legacy INTx (`INT#A`–`INT#D`):** Uses physical shared interrupt pins routed to the interrupt controller. Multiple devices share an IRQ line, requiring every handler on that line to check its device on each interrupt.
- **MSI / MSI-X:** Delivers interrupts as **in-band memory writes** to a special CPU address. Eliminates pin sharing, reduces latency, and allows multiple per-queue interrupt vectors.

---

## Scenario-Based Questions

### 10. Your `probe()` function succeeds, but reading a device register via `readl()` returns `0xFFFFFFFF`. What are the likely causes?
**Answer:**
`0xFFFFFFFF` (all 1s) is the classic PCI **master abort / unsupported request** pattern:
1. Forgot to call `pci_enable_device(dev)` (memory decoding is still disabled in `PCI_COMMAND`).
2. Mapped the wrong BAR index or forgot `ioremap()`.
3. The device was hot-unplugged or powered down.

---

## Common Misconceptions to Avoid
- **Misconception:** `pci_resource_end()` returns the first address *after* the region.
  - **Correction:** It returns the **last usable address** of the region (`len = end - start + 1`).
- **Misconception:** `pci_get_device()` can be called anywhere, including interrupt handlers.
  - **Correction:** It **cannot** be called from interrupt context, and you **must** call `pci_dev_put()` when done.

## Key Points Interviewers Test
- BDF addressing & 3 PCI address spaces.
- `probe()` / `remove()` lifecycle and error-path cleanup.
- `pci_enable_device()`, `pci_request_regions()`, `pci_resource_*()`, `ioremap()`.
- Prefetchable vs non-prefetchable MMIO.
- Legacy shared IRQs vs MSI/MSI-X.
