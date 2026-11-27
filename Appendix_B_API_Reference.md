# Appendix B: Important Kernel APIs Reference

## Module & Char Driver APIs (Ch 2–3, 6)
- `module_init(fn)` / `module_exit(fn)` — Register module load/unload functions.
- `EXPORT_SYMBOL(sym)` / `EXPORT_SYMBOL_GPL(sym)` — Export symbol to other modules.
- `alloc_chrdev_region(&dev, firstminor, count, name)` — Dynamically allocate major/minor numbers.
- `cdev_init(&cdev, &fops)` / `cdev_add(&cdev, dev, count)` / `cdev_del(&cdev)` — Char device lifecycle.
- `copy_to_user(to, from, n)` / `copy_from_user(to, from, n)` — Safe user/kernel memory copy.
- `wait_event_interruptible(wq, condition)` / `wake_up_interruptible(&wq)` — Blocking I/O sleep/wake.

## Concurrency & Locking APIs (Ch 5)
- `mutex_lock(&m)` / `mutex_unlock(&m)` — Sleeping mutex (process context only).
- `spin_lock_irqsave(&lock, flags)` / `spin_unlock_irqrestore(&lock, flags)` — Spinlock safe in IRQ context.
- `atomic_inc(&v)` / `atomic_dec_and_test(&v)` — Lock-free atomic integer operations.
- `wait_for_completion(&c)` / `complete(&c)` — Thread-to-thread completion signaling.

## Time, Memory & Hardware APIs (Ch 7–10, 15)
- `msecs_to_jiffies(m)` / `time_before(a, b)` — Safe jiffies math.
- `schedule_work(&work)` — Defer work to a process-context workqueue.
- `kmalloc(size, GFP_KERNEL)` / `kzalloc(size, GFP_KERNEL)` / `kfree(ptr)` — Physically contiguous memory.
- `vmalloc(size)` / `vfree(ptr)` — Virtually contiguous memory.
- `ioremap(phys, size)` / `iounmap(virt)` — Map MMIO device registers.
- `ioread32(addr)` / `iowrite32(val, addr)` — Portable MMIO accessors.
- `request_irq(irq, handler, flags, name, dev)` / `free_irq(irq, dev)` — Register/free ISR.
- `remap_pfn_range(vma, addr, pfn, size, prot)` — Map physical pages to user space in `mmap`.
- `dma_alloc_coherent(dev, size, &dma_handle, flag)` / `dma_map_single(dev, ptr, size, dir)` — DMA APIs.

## Bus & Subsystem APIs (Ch 12–14, 16–18)
- `pci_register_driver(&drv)` / `pci_enable_device(pdev)` / `pci_request_regions(pdev, name)` — PCI setup.
- `usb_register(&drv)` / `usb_alloc_urb(iso, gfp)` / `usb_submit_urb(urb, gfp)` — USB transfers.
- `class_create(owner, name)` / `device_create(cls, parent, devt, drvdata, fmt, ...)` — Sysfs & `/dev` node creation.
- `alloc_disk(minors)` / `add_disk(gd)` / `del_gendisk(gd)` — Block disk registration.
- `alloc_netdev(sizeof_priv, name, setup)` / `register_netdev(dev)` / `netif_rx(skb)` — Network driver APIs.
