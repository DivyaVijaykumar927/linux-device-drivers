# Chapter 9 Quick Revision Sheet — Communicating with Hardware

## Key Definitions (One-Liners)
- **PMIO (I/O Ports):** Separate 64-KB address space (on x86) accessed via `IN`/`OUT` instructions.
- **MMIO (I/O Memory):** Device registers/memory mapped into the normal physical memory address space.
- **Memory Barrier:** Compiler/CPU fence preventing instruction reordering across critical I/O operations.
- **`ioremap()`:** Maps physical I/O memory addresses into kernel virtual address space (uncached).

## Important APIs

| API | Purpose | Signature | Return Value |
|---|---|---|---|
| `barrier()` | Compiler-only memory barrier | `void barrier(void)` | `void` |
| `rmb()` / `wmb()` / `mb()` | Hardware read / write / full barrier | `void rmb(void)` (etc.) | `void` |
| `request_region()` | Claim exclusive I/O port range | `struct resource *request_region(unsigned long first, unsigned long n, const char *name)` | Non-`NULL` on success, `NULL` on failure |
| `release_region()` | Release I/O port range | `void release_region(unsigned long start, unsigned long n)` | `void` |
| `inb()`/`inw()`/`inl()` | Read 8/16/32-bit I/O port | `unsigned inb(unsigned port)` | Value read |
| `outb()`/`outw()`/`outl()` | Write 8/16/32-bit I/O port | `void outb(unsigned char byte, unsigned port)` | `void` |
| `insb()`/`outsb()` (w/l) | String I/O (count items to 1 port) | `void insb(unsigned port, void *addr, unsigned long count)` | `void` |
| `request_mem_region()` | Claim exclusive I/O memory range | `struct resource *request_mem_region(unsigned long start, unsigned long len, char *name)` | Non-`NULL` on success, `NULL` on failure |
| `release_mem_region()` | Release I/O memory range | `void release_mem_region(unsigned long start, unsigned long len)` | `void` |
| `ioremap()` / `iounmap()` | Map/unmap physical MMIO to virtual | `void *ioremap(unsigned long phys_addr, unsigned long size)` | Kernel virtual address (or `NULL`) |
| `ioread8/16/32()` | Portable MMIO read | `unsigned int ioread8(void *addr)` | Value read |
| `iowrite8/16/32()` | Portable MMIO write | `void iowrite8(u8 value, void *addr)` | `void` |
| `ioport_map()` / `unmap()` | Remap I/O ports as MMIO | `void *ioport_map(unsigned long port, unsigned int count)` | Virtual address |

## Important Data Structures
- **`struct resource`:** Represents an allocated I/O port or I/O memory range in the kernel resource tree (`/proc/ioports`, `/proc/iomem`).

## Important Commands / Tools
- `cat /proc/ioports` — View all claimed I/O port ranges.
- `cat /proc/iomem` — View all claimed I/O memory ranges.
- `dd if=/dev/short0 bs=1 count=1 | od -t x1` — Read 1 byte from parallel port `0x378`.

## Important Workflows
**I/O Port Workflow:** `request_region()` → `inb()`/`outb()` (+ `wmb()` if ordering needed) → `release_region()`.
**I/O Memory Workflow:** `request_mem_region()` → `ioremap()` → `ioread32()`/`iowrite32()` (+ `rmb()`/`wmb()`) → `iounmap()` → `release_mem_region()`.

## Critical Concepts & Common Interview Points
- Never use `check_region()` or `check_mem_region()` (non-atomic race condition).
- Never dereference `ioremap()` pointers directly; use `ioread*`/`iowrite*` or `read*`/`write*`.
- `volatile` does **not** prevent CPU hardware reordering; use `rmb()`/`wmb()`/`mb()`.
- No 64-bit port I/O exists (`inl`/`outl` is max).

## Chapter at a Glance

```mermaid
flowchart LR
    HW["Hardware Registers"] --> PMIO["I/O Ports (PMIO)"]
    HW --> MMIO["I/O Memory (MMIO)"]
    PMIO --> P1["request_region() -> inb/outb -> release_region()"]
    MMIO --> M1["request_mem_region() -> ioremap() -> ioread/iowrite -> iounmap() -> release_mem_region()"]
    P1 --> MB["Memory Barriers: barrier(), rmb(), wmb(), mb()"]
    M1 --> MB
```
