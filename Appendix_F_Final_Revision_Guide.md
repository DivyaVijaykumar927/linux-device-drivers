# Appendix F: Final Revision Guide

Use this 5-step checklist before interviews or exams:
1. **Context Rules:** Know what runs in **Process Context** (can sleep, can use `mutex`, `GFP_KERNEL`, `copy_to_user`) vs. **Interrupt/Atomic Context** (cannot sleep, must use `spin_lock_irqsave`, `GFP_ATOMIC`).
2. **Memory Rules:** Know `kmalloc` (physically contiguous, fast) vs. `vmalloc` (virtually contiguous, slower) vs. `ioremap` (MMIO) vs. `dma_alloc_coherent` (DMA).
3. **Driver Lifecycles:**
   - **Char:** `alloc_chrdev_region` → `cdev_init` → `cdev_add` → `open`/`read`/`write`/`unlocked_ioctl`/`release` → `cdev_del` → `unregister_chrdev_region`.
   - **PCI:** `pci_register_driver` → `probe` (`pci_enable_device` → `pci_request_regions` → `ioremap` → `request_irq`) → `remove`.
   - **USB:** `usb_register` → `probe` → `usb_alloc_urb` → `usb_fill_*_urb` → `usb_submit_urb` → `disconnect`.
4. **Synchronization:** Never hold a spinlock while sleeping; always acquire locks in a consistent order to prevent ABBA deadlocks.
5. **Portability:** Use `u8`/`u32` for fixed sizes, `le32_to_cpu()`/`be32_to_cpu()` for endianness, and `struct list_head` + `container_of()` for linked lists.
