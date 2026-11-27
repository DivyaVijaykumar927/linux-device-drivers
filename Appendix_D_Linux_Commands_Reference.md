# Appendix D: Important Linux Commands Reference

| Command | Purpose | Chapter |
|---|---|---|
| `insmod <mod.ko>` | Load a kernel module directly | Ch 2 |
| `modprobe <mod>` | Load a module and its dependencies | Ch 2 |
| `rmmod <mod>` | Unload a kernel module | Ch 2 |
| `lsmod` | List loaded kernel modules (reads `/proc/modules`) | Ch 2 |
| `modinfo <mod.ko>` | Display module metadata, license, parameters | Ch 2 |
| `mknod /dev/name c MAJ MIN` | Manually create a character device node | Ch 3 |
| `dmesg` | View the kernel log ring buffer (`printk` output) | Ch 4 |
| `strace <cmd>` | Trace system calls made by a user-space program | Ch 4 |
| `lspci -vv` | List PCI devices, BARs, and IRQs | Ch 12 |
| `lsusb -v` | List USB devices, configurations, and endpoints | Ch 13 |
| `udevadm monitor` | Watch kernel `uevent`s and `udev` rules in real time | Ch 14 |
| `cat /proc/interrupts` | View IRQ numbers, handlers, and interrupt counts | Ch 10 |
| `cat /proc/ioports` / `/proc/iomem` | View claimed I/O port and MMIO regions | Ch 9 |
| `cat /proc/slabinfo` | View kernel slab allocator cache statistics | Ch 8 |
