# Chapter 12 Quick Revision Sheet — PCI Drivers

## Key Definitions (One-Liners)
- **PCI:** High-speed, platform-independent peripheral bus with jumperless autodetection.
- **BDF:** `Domain:Bus:Device.Function` (16:8:5:3 bits) hardware address of a PCI function.
- **Configuration Space:** 256-byte (4 KB in PCIe) per-function register space accessed via geographical addressing.
- **BAR (Base Address Register):** Config register (`BAR0`–`BAR5`) holding a device's assigned MMIO or I/O port range.
- **MSI:** Message Signaled Interrupts—in-band memory writes replacing physical IRQ pins.

## Important APIs
| API | Purpose | Return Value |
|---|---|---|
| `pci_register_driver(drv)` | Register `struct pci_driver` with PCI core | `0` on success, `< 0` on error |
| `pci_unregister_driver(drv)` | Unregister driver & call `remove()` on bound devices | `void` |
| `pci_enable_device(dev)` | Wake device & enable I/O/mem decoding + IRQ | `0` on success, `< 0` on error |
| `pci_request_regions(dev, name)` | Claim all I/O and memory BARs | `0` on success, `< 0` on error |
| `pci_resource_start(dev, bar)` | First physical address/port of `bar` (0–5) | `resource_size_t` / `unsigned long` |
| `pci_resource_end(dev, bar)` | **Last usable** address/port of `bar` | `resource_size_t` / `unsigned long` |
| `pci_resource_flags(dev, bar)` | Resource flags (`IORESOURCE_IO`, `IORESOURCE_MEM`, `IORESOURCE_PREFETCH`) | `unsigned long` |
| `pci_read_config_{byte,word,dword}(dev, where, &val)` | Read 1/2/4 bytes from config space (auto little-endian conversion) | `0` on success |
| `pci_enable_msi(dev)` | Enable MSI for `dev` (modern: `pci_alloc_irq_vectors()`) | `0` on success |
| `pci_get_device(v, d, from)` | Find PCI device (increments refcount; pair with `pci_dev_put()`) | `struct pci_dev *` or `NULL` |

## Important Data Structures
- **`struct pci_dev`**: Represents a single PCI function in the kernel (`dev->irq`, `dev->bus`, `dev->devfn`).
- **`struct pci_device_id`**: Matches vendor, device, subvendor, subdevice, class (`PCI_DEVICE()`, `PCI_DEVICE_CLASS()`).
- **`struct pci_driver`**: Driver descriptor (`name`, `id_table`, `probe`, `remove`, `suspend`, `resume`).
- **`struct pci_ops`**: Low-level bus config-space `read` and `write` callbacks.

## Important Commands & Sysfs Paths
- `lspci -vv` — List PCI devices, BARs, and IRQs.
- `/sys/bus/pci/devices/<BDF>/` — `vendor`, `device`, `class`, `irq`, `resource`, `config`.
- `/sys/bus/pci/drivers/<name>/new_id` — Dynamically bind a new PCI ID to a loaded driver.

## Important Workflows (`probe()` Sequence)
1. `pci_enable_device(dev)`
2. `pci_request_regions(dev, DRV_NAME)`
3. `pci_resource_start/len/flags(dev, bar)` -> `ioremap()`
4. `pci_set_master(dev)` (if DMA)
5. `pci_enable_msi(dev)` + `request_irq()`

## Chapter at a Glance
```mermaid
flowchart LR
    ID["pci_device_id + MODULE_DEVICE_TABLE"] --> DRV["struct pci_driver"]
    DRV --> REG["pci_register_driver()"]
    REG -->|Match| PROBE["probe(dev, id)"]
    PROBE --> EN["pci_enable_device()"]
    EN --> REQ["pci_request_regions()"]
    REQ --> MAP["pci_resource_*() + ioremap()"]
    MAP --> IRQ["pci_enable_msi() + request_irq()"]
```
