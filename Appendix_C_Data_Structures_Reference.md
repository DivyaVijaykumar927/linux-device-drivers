# Appendix C: Important Data Structures Reference

| Structure | Header | Purpose | Chapter |
|---|---|---|---|
| `struct file_operations` | `<linux/fs.h>` | Function pointers (`open`, `read`, `write`, `unlocked_ioctl`, `mmap`) for char drivers | Ch 3, 6 |
| `struct file` | `<linux/fs.h>` | Represents an open file descriptor (`f_pos`, `f_flags`, `private_data`) | Ch 3 |
| `struct inode` | `<linux/fs.h>` | Represents a file on disk/filesystem (`i_rdev`, `i_cdev`) | Ch 3 |
| `struct cdev` | `<linux/cdev.h>` | Kernel's internal representation of a character device | Ch 3 |
| `struct list_head` | `<linux/list.h>` | Intrusive doubly-linked circular list node | Ch 11 |
| `struct work_struct` | `<linux/workqueue.h>` | Deferred work item executed in process context | Ch 7 |
| `struct timer_list` | `<linux/timer.h>` | Kernel timer executed in softirq context | Ch 7 |
| `struct pci_driver` | `<linux/pci.h>` | PCI driver descriptor (`id_table`, `probe`, `remove`) | Ch 12 |
| `struct urb` | `<linux/usb.h>` | USB Request Block for asynchronous USB transfers | Ch 13 |
| `struct kobject` | `<linux/kobject.h>` | Base object for sysfs entries and reference counting | Ch 14 |
| `struct vm_area_struct` | `<linux/mm.h>` | Process virtual memory region (`vm_start`, `vm_end`, `vm_ops`) | Ch 15 |
| `struct gendisk` | `<linux/genhd.h>` | Represents a block disk or partition | Ch 16 |
| `struct bio` | `<linux/bio.h>` | Active block I/O transfer descriptor | Ch 16 |
| `struct net_device` | `<linux/netdevice.h>` | Represents a network interface (`eth0`) | Ch 17 |
| `struct sk_buff` | `<linux/skbuff.h>` | Network packet buffer | Ch 17 |
| `struct tty_driver` | `<linux/tty_driver.h>` | TTY driver descriptor and operations | Ch 18 |
