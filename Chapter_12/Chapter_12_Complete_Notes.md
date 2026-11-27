# Chapter 12 – PCI Drivers

## Chapter Overview
- **What this chapter teaches:** How Linux device drivers discover, configure, and communicate with peripherals connected to system buses—with a deep focus on the **Peripheral Component Interconnect (PCI)** bus, and a comparative tour of legacy and alternative buses (**ISA**, **PC/104**, **MCA**, **EISA**, **VLB**, **SBus**, **NuBus**, and **External Buses**).
- **Why this chapter is important:** On modern desktops, servers, and embedded systems, PCI and its successor **PCI Express (PCIe)** are the primary high-speed peripheral buses. Unlike legacy ISA devices that required manual jumper settings and risky port probing, PCI provides **geographical addressing** and a standardized **Configuration Space** that enables automatic hardware discovery and conflict-free resource allocation.
- **What you'll understand after completing it:**
  - How PCI bus hierarchy, bridges, and **Domain:Bus:Device.Function (BDF)** addressing work.
  - How the 256-byte PCI Configuration Space (and 4 KB PCIe Extended Configuration Space) is structured and accessed.
  - How to write a complete PCI driver using `struct pci_device_id`, `MODULE_DEVICE_TABLE`, `struct pci_driver`, `probe()`, and `remove()`.
  - How to enable a PCI device, claim its **Base Address Registers (BARs)**, map I/O and memory regions, and handle PCI interrupts (including modern **Message Signaled Interrupts (MSI)**).
  - Why legacy buses like ISA, MCA, EISA, VLB, SBus, and NuBus existed and how their design influenced modern Linux bus abstractions.
- **How it connects to previous/upcoming chapters:**
  - Builds on **Chapter 9** (I/O Ports and I/O Memory: `inb`/`outb`, `ioremap()`, `readb`/`writeb`) and **Chapter 10** (Interrupt Handling: `request_irq()`, shared IRQs).
  - Prepares you for **Chapter 13** (USB Drivers) and **Chapter 14** (The Linux Device Model), which generalize the bus/device/driver model introduced here.

---

## Prerequisites
Before diving into PCI drivers, ensure you are comfortable with:
1. **I/O Ports vs. Memory-Mapped I/O (MMIO):** Hardware registers can be accessed either via dedicated CPU I/O instructions (`inb`/`outb` on x86) or by mapping device memory into the CPU's physical address space (`ioremap()` + `readl()`/`writel()`).
2. **Interrupt Requests (IRQs):** Hardware signals the CPU when an event occurs. In PCI, interrupt lines are **level-triggered** and **shareable**, meaning multiple devices can share the same IRQ line.
3. **Endianness:** Multi-byte integers can be stored in **little-endian** (least significant byte first, e.g., x86) or **big-endian** (most significant byte first). PCI configuration registers are **always little-endian**.
4. **Kernel Modules & Reference Counting:** Drivers are often loaded as kernel modules (`module_init`/`module_exit`) and use reference counting (`pci_dev_get`/`pci_dev_put`) to prevent structures from being freed while in use.

---

## Complete Chapter Content

### 1. The PCI Interface

**Precise Technical Definition**
**Peripheral Component Interconnect (PCI)** is a complete hardware and software bus specification defining electrical signaling, mechanical form factors, transaction protocols, and a standardized configuration address space for connecting peripherals to a host processor.

**Easy-to-Understand Definition**
PCI is the standard "highway" inside a computer that lets add-on cards (like network cards, graphics cards, and storage controllers) plug into the motherboard and automatically tell the operating system who they are and what resources they need—without manual switches or guessing.

**Why Is This Needed?**
The older **Industry Standard Architecture (ISA)** bus was slow, tied to the x86 PC architecture, and lacked automatic configuration—forcing users to physically set jumpers on boards and drivers to probe I/O ports blindly. PCI was designed with three main goals:
1. **Higher performance:** 33 MHz / 66 MHz / 133 MHz clocks and 32-bit / 64-bit data paths (and later point-to-point serial lanes in PCIe).
2. **Platform independence:** Works across x86 (IA-32/x86_64), PowerPC, Alpha, SPARC64, ARM64, and IA-64.
3. **Jumperless autodetection:** Devices are configured automatically at boot time via a dedicated configuration space.

---

### 2. PCI Addressing & Bus Hierarchy

**Precise Technical Definition**
Every PCI peripheral function is uniquely identified at the hardware level by a **BDF (Bus, Device, Function)** tuple—extended in Linux with a 16-bit **PCI Domain** (`Domain:Bus:Device.Function`):
- **Domain:** 16 bits (allows systems with more than 256 buses).
- **Bus:** 8 bits (up to 256 buses per domain, numbered `0x00`–`0xff`).
- **Device:** 5 bits (up to 32 devices per bus, numbered `0x00`–`0x1f`).
- **Function:** 3 bits (up to 8 functions per multifunction device, numbered `0`–`7`).

In Linux, drivers rarely manipulate raw 16-bit BDF numbers directly; instead, the kernel represents each PCI function as a `struct pci_dev`.

**Easy-to-Understand Definition**
Think of a PCI address like a street address: **Domain** is the city, **Bus** is the street, **Device** is the building number, and **Function** is the apartment number (for cards that do multiple jobs, like a sound card with a built-in game port or a USB controller with multiple ports).

**How It Works Internally**
1. **Tree Topology:** A PCI system is a tree rooted at **Bus 0** (connected to the CPU and RAM via a **Host Bridge**). Additional buses are connected via **PCI-to-PCI Bridges** (or **CardBus Bridges** / **ISA Bridges**).
2. **Three Address Spaces:** Every PCI device responds to three distinct address spaces:
   - **Memory Space** (32-bit or 64-bit): Shared by all devices on the bus; accessed via `ioremap()` + `readb()`/`writel()`.
   - **I/O Port Space** (32-bit, up to 4 GB): Shared by all devices on the bus; accessed via `inb()`/`outb()` or `ioread8()`/`iowrite8()`.
   - **Configuration Space** (256 bytes for PCI, 4 KB for PCIe): Uses **geographical addressing**—each slot is selected individually so configuration queries never collide.

**Diagram: Typical PCI System Hierarchy**
```mermaid
flowchart TD
    CPU["CPU & RAM"] --> HB["Host Bridge"]
    HB --> BUS0["PCI Bus 0 (Root Bus)"]
    BUS0 --> DEV1["0000:00:02.0 USB Controller"]
    BUS0 --> BR1["0000:00:06.0 PCI-to-PCI Bridge"]
    BUS0 --> ISA_BR["0000:00:07.0 ISA Bridge"]
    BUS0 --> CB_BR["0000:00:0c.0 CardBus Bridge"]
    BR1 --> BUS1["PCI Bus 1"]
    BUS1 --> DEV2["0000:01:00.0 Ethernet Controller"]
```

**Technical Example (Inspecting PCI Addressing in Linux)**
```bash
# List PCI devices in Domain:Bus:Device.Function format
$ lspci
0000:00:00.0 Host bridge: ...
0000:00:02.0 USB Controller: ...
0000:00:10.0 Ethernet controller: ...

# Inspect sysfs representation
$ ls /sys/bus/pci/devices/0000:00:10.0/
class  config  device  irq  power  resource  subsystem_device  subsystem_vendor  vendor
```

> **Interview Insight 💡**
> *Q: What are the three address spaces in PCI, and how does geographical addressing work?*
> Strong answers explain Memory, I/O Port, and Configuration space, noting that Memory and I/O are shared bus cycles while Configuration Space uses geographical addressing (slot-specific IDSEL lines in conventional PCI, or ECAM memory-mapped offsets in PCIe) so devices can be safely queried before their BARs are assigned.

---

### 3. Boot Time & Configuration Registers

**Precise Technical Definition**
At power-on, a PCI device is **inactive**: it has no memory or I/O ports mapped into the CPU's address space, and interrupts are disabled. It responds *only* to configuration transactions. During boot, system firmware (BIOS, UEFI, NVRAM, or PROM) or the Linux kernel scans all buses, reads each device's **Configuration Space**, and assigns non-overlapping memory/I/O addresses and IRQ lines.

**Configuration Space Layout (First 64 Bytes Standardized)**
Every PCI device has at least **256 bytes** of configuration space (PCIe extends this to **4096 bytes / 4 KB**). The first 64 bytes are standardized:
- `0x00`–`0x03`: **Vendor ID** (16-bit, e.g., `0x8086` for Intel) & **Device ID** (16-bit). Together, they form the device's **signature**.
- `0x04`–`0x07`: **Command Register** (enables I/O, Memory, Bus Mastering) & **Status Register**.
- `0x08`–`0x0B`: **Revision ID** (8-bit) & **Class Code** (24-bit; top 8 bits = base class, e.g., network, storage).
- `0x10`–`0x27`: **Base Address Registers (BAR0 – BAR5)** (six 32-bit registers).
- `0x2C`–`0x2F`: **Subsystem Vendor ID** & **Subsystem Device ID** (differentiates boards using the same generic controller chip).
- `0x3C`–`0x3D`: **IRQ Line** (8-bit, assigned by firmware) & **IRQ Pin** (8-bit, `0` = no IRQ, `1`–`4` = `INT#A`–`INT#D`).

> **Important Note on Endianness:** All PCI configuration registers are **little-endian**. Linux's `pci_read_config_word()` and `pci_read_config_dword()` automatically convert from little-endian to the host CPU's native byte order.

---

### 4. `struct pci_device_id` and `MODULE_DEVICE_TABLE`

**Precise Technical Definition**
`struct pci_device_id` (defined in `<linux/mod_devicetable.h>`) declares the PCI devices a driver supports. `MODULE_DEVICE_TABLE(pci, table_name)` exports this table to userspace (`depmod` -> `modules.pcimap` / `modules.alias`) so `udev` / hotplug can automatically load the driver when matching hardware is detected.

**Technical Example**
```c
#include <linux/pci.h>

static const struct pci_device_id my_pci_ids[] = {
    { PCI_DEVICE(PCI_VENDOR_ID_INTEL, 0x100e) },
    { PCI_DEVICE_CLASS((PCI_CLASS_SERIAL_USB << 8) | 0x20, ~0) },
    { 0, } /* Terminating all-zero entry */
};
MODULE_DEVICE_TABLE(pci, my_pci_ids);
```
- `PCI_DEVICE(vendor, device)`: Matches exact vendor and device IDs; sets `subvendor` and `subdevice` to `PCI_ANY_ID`.
- `PCI_DEVICE_CLASS(class, mask)`: Matches devices by PCI class code.
- `driver_data`: Optional `kernel_ulong_t` field to pass per-device private data to `probe()`.

---

### 5. Registering a PCI Driver (`struct pci_driver`, `probe`, `remove`)

**Precise Technical Definition**
A PCI driver registers itself with the PCI core by populating a `struct pci_driver` and calling `pci_register_driver()` in its `module_init` function (and `pci_unregister_driver()` in `module_exit`).

**How It Works Internally**
1. `pci_register_driver(&my_driver)` registers the driver with the PCI core (creating `/sys/bus/pci/drivers/<name>/`).
2. It returns `0` on success (even if **zero** matching devices are currently present—supporting hotplug and dynamic `new_id` binding via `/sys/bus/pci/drivers/<name>/new_id`).
3. When a matching `struct pci_dev` is found, the PCI core invokes `driver->probe(dev, id)`.
4. When the device is unplugged or `pci_unregister_driver()` is called, the PCI core invokes `driver->remove(dev)`.

**Technical Example**
```c
static int my_probe(struct pci_dev *dev, const struct pci_device_id *id)
{
    /* Initialize device (enable, request regions, map BARs, request IRQ) */
    return 0;
}

static void my_remove(struct pci_dev *dev)
{
    /* Free IRQ, unmap BARs, release regions, disable device */
}

static struct pci_driver my_pci_driver = {
    .name     = "my_pci_drv",
    .id_table = my_pci_ids,
    .probe    = my_probe,
    .remove   = my_remove,
    /* Optional: .suspend, .resume (or dev_pm_ops in modern kernels) */
};

static int __init my_init(void)
{
    return pci_register_driver(&my_pci_driver);
}

static void __exit my_exit(void)
{
    pci_unregister_driver(&my_pci_driver);
}
module_init(my_init);
module_exit(my_exit);
```

---

### 6. Old-Style PCI Probing

In kernels prior to 2.6, drivers manually walked the global PCI device list. That was removed because concurrent hotplug removal could crash the kernel. If a driver must search for a device outside `probe()`, it uses reference-counted helpers (which **cannot** be called from interrupt context):
- `pci_get_device(vendor, device, from)`
- `pci_get_subsys(vendor, device, ss_vendor, ss_device, from)`
- `pci_get_slot(bus, devfn)`
- **Must** call `pci_dev_put(dev)` when done to decrement the reference count.

---

### 7. Enabling the Device, Accessing Config Space, BARs, and Interrupts

#### Enabling the Device & Claiming Regions
Before accessing any I/O, memory, or IRQ resource, `probe()` **must** call:
- `pci_enable_device(struct pci_dev *dev)`: Wakes up the device, enables its I/O/memory decoding, and assigns its IRQ if needed (e.g., CardBus).
- `pci_request_regions(struct pci_dev *dev, const char *res_name)`: Reserves all I/O and memory BARs for this driver so no other driver can claim them. (Release with `pci_release_regions(dev)` in `remove()`).

#### Accessing Configuration Space
```c
u8 rev;
pci_read_config_byte(dev, PCI_REVISION_ID, &rev);
pci_write_config_word(dev, PCI_COMMAND, cmd_val);
```
- 8-bit, 16-bit, and 32-bit variants: `pci_read_config_{byte,word,dword}()` and `pci_write_config_{byte,word,dword}()`.
- Bus-level variants (when no `struct pci_dev *` is available): `pci_bus_read_config_*()` and `pci_bus_write_config_*()`.

#### Accessing I/O and Memory Spaces (BARs)
A PCI device has up to **6 Base Address Registers (BAR 0–5)**. A 64-bit memory region consumes two consecutive 32-bit BARs.
- `pci_resource_start(dev, bar)`: Returns the first physical address (or I/O port) of `bar`.
- `pci_resource_end(dev, bar)`: Returns the **last** usable address of `bar`.
- `pci_resource_len(dev, bar)`: Returns the length (`end - start + 1`, or `0` if unused).
- `pci_resource_flags(dev, bar)`: Returns flags from `<linux/ioport.h>`:
  - `IORESOURCE_IO`: Port-mapped I/O.
  - `IORESOURCE_MEM`: Memory-mapped I/O (MMIO).
  - `IORESOURCE_PREFETCH`: Memory is prefetchable (CPU can cache/combine writes, e.g., video RAM; control registers must **not** be prefetchable).
  - `IORESOURCE_READONLY`: Write-protected.

#### PCI Interrupts & MSI
- **Legacy INTx:** Firmware writes the assigned IRQ number into `PCI_INTERRUPT_LINE` (`dev->irq`). Drivers simply use `dev->irq` (or read `PCI_INTERRUPT_LINE`) with `request_irq(dev->irq, handler, IRQF_SHARED, name, dev)`.
- **Message Signaled Interrupts (MSI / MSI-X):** Modern PCI/PCIe devices prefer MSI, which delivers interrupts as in-band memory writes rather than physical pins—eliminating IRQ sharing overhead and supporting multiple per-queue vectors.
  - LDD3-era API: `pci_enable_msi(dev)` (and `pci_disable_msi(dev)`).
  - Modern Linux API: `pci_alloc_irq_vectors(dev, min_vecs, max_vecs, PCI_IRQ_MSI | PCI_IRQ_MSIX)` + `pci_irq_vector(dev, nr)`.

---

### 8. Hardware Abstractions (`struct pci_ops`)
To support diverse PCI host controllers across architectures, the kernel abstracts configuration space access using `struct pci_ops`:
```c
struct pci_ops {
    int (*read)(struct pci_bus *bus, unsigned int devfn, int where, int size, u32 *val);
    int (*write)(struct pci_bus *bus, unsigned int devfn, int where, int size, u32 val);
};
```
When a driver calls `pci_read_config_byte(dev, where, val)`, it delegates to `dev->bus->ops->read(dev->bus, dev->devfn, where, 1, &val)`.

---

### 9. A Look Back: ISA
- **Overview:** The **Industry Standard Architecture (ISA)** bus is a legacy 8/16-bit PC bus. It lacks geographical addressing, is tightly coupled to x86, and required manual jumpers or risky port probing.
- **Hardware Resources:**
  - **I/O Ports:** x86 supports 64 KB, but old ISA cards only decoded the **lowest 10 address lines** (limiting usable space to 1024 ports, `0x000`–`0x3FF`, with aliasing at `0x740`, `0xB40`, etc.).
  - **Memory:** Only `640 KB – 1 MB` (shared with BIOS/VGA) and `15 MB – 16 MB` (unsupported by Linux).
  - **Interrupts:** Edge-triggered, limited lines, not originally designed for sharing.
- **ISA Programming:** Uses `isa_readb()`/`isa_writeb()` and manual port/IRQ probing.
- **Plug-and-Play (PnP):** Added a 64-bit hardwired serial ID and a **Card Select Number (CSN)** to simulate geographical addressing on ISA, but was complex and largely superseded by PCI.

---

### 10. PC/104 and PC/104+
Industrial single-board computer standards that allow vertical stacking of circuit boards:
- **PC/104:** Electrically and logically identical to **ISA**.
- **PC/104+:** Electrically and logically identical to **PCI**.
- Software sees no difference from desktop ISA/PCI.

---

### 11. Other PC Buses
- **MCA (Micro Channel Architecture):** IBM PS/2 bus with 32-bit lines, multimaster DMA, shared IRQs, and **Programmable Option Select (POS)** configuration registers. Checked via `MCA_bus`.
- **EISA (Extended ISA):** 32-bit backwards-compatible extension to ISA with jumperless software configuration. Checked via `EISA_bus`; kernel support in `drivers/eisa/`.
- **VLB (VESA Local Bus):** Added a third lengthwise slot to ISA for faster video/IDE; no special kernel support.

---

### 12. SBus, NuBus, and External Buses
- **SBus (SPARC workstations):** Processor-independent I/O bus using **IOMMU** (virtual addresses for DMA), massive geographical addressing, and **Forth** language PROMs for self-initialization.
- **NuBus (Older M68k Macs):** Fully memory-mapped, geographically addressed, but poorly documented (required reverse engineering in `drivers/nubus/nubus.c`).
- **External Buses (USB, FireWire, IEEE 1284, PCMCIA/CardBus, SCSI):** Split into a **two-level driver architecture**:
  1. **Controller Driver:** Manages the host controller hardware (often a PCI device, e.g., `ehci-hcd`).
  2. **Client Driver:** Manages the specific peripheral plugged into the bus (e.g., `sd.c` for SCSI disks, USB mass storage).

---

## Chapter Summary
PCI revolutionized peripheral interfacing by introducing **geographical addressing** and a standardized **Configuration Space**, eliminating manual jumpers and unsafe probing. A Linux PCI driver declares supported hardware via `struct pci_device_id` and `MODULE_DEVICE_TABLE`, registers callbacks via `struct pci_driver`, and in `probe()` enables the device (`pci_enable_device()`), claims its BARs (`pci_request_regions()`), maps resources (`pci_resource_start()` + `ioremap()`), and registers an interrupt handler (using `dev->irq` or MSI).

## Important Terminology (Glossary)
| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **PCI** | Peripheral Component Interconnect | Standard high-speed internal computer bus | Motherboards, add-on cards |
| **BDF** | Bus, Device, Function | Unique hardware address of a PCI function | `lspci`, `/sys/bus/pci/devices/` |
| **BAR** | Base Address Register | Config register holding a device's memory/I/O range | `pci_resource_start()` |
| **MMIO** | Memory-Mapped I/O | Accessing device registers like RAM | `ioremap()`, `readl()` |
| **MSI** | Message Signaled Interrupts | Interrupts delivered as memory writes instead of pins | `pci_enable_msi()` |
| **IOMMU** | I/O Memory Management Unit | Translates device virtual addresses to physical RAM | SBus, modern PCIe DMA |

## Coverage Verification Table
| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| The PCI Interface | PCI goals, clock, autodetection | ✅ | ✅ | ✅ | ✅ | ✅ |
| PCI Addressing | BDF, domains, bridges, 3 spaces | ✅ | ✅ | ✅ | ✅ | ✅ |
| Boot Time | Power-on, firmware, sysfs | ✅ | ✅ | ✅ | — | ✅ |
| Configuration Registers | 256B space, IDs, `pci_device_id` | ✅ | ✅ | ✅ | — | ✅ |
| Registering a PCI Driver | `pci_driver`, `probe`, `remove` | ✅ | ✅ | ✅ | — | ✅ |
| Old-Style PCI Probing | `pci_get_device`, `pci_dev_put` | ✅ | ✅ | ✅ | — | ✅ |
| Enabling the PCI Device | `pci_enable_device`, `pci_request_regions` | ✅ | ✅ | ✅ | — | ✅ |
| Accessing Config Space | `pci_read_config_*`, `pci_write_config_*` | ✅ | ✅ | ✅ | — | ✅ |
| Accessing I/O & Memory | BARs, `pci_resource_*`, prefetchable | ✅ | ✅ | ✅ | — | ✅ |
| PCI Interrupts | `PCI_INTERRUPT_LINE`, shared IRQs, MSI | ✅ | ✅ | ✅ | — | ✅ |
| Hardware Abstractions | `struct pci_ops` | ✅ | ✅ | ✅ | — | ✅ |
| A Look Back: ISA | Resources, programming, PnP | ✅ | — | ✅ | — | ✅ |
| PC/104 and PC/104+ | Stackable ISA/PCI | ✅ | — | ✅ | — | ✅ |
| Other PC Buses | MCA, EISA, VLB | ✅ | — | ✅ | — | ✅ |
| SBus, NuBus, External | SPARC IOMMU, Mac, 2-level external | ✅ | — | ✅ | — | ✅ |
