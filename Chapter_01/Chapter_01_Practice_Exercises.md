# Chapter 1 Practice Exercises — An Introduction to Device Drivers

## Conceptual Questions
1. Explain in your own words why a device driver should provide **mechanism** and not **policy**. Give one example from outside the book.
2. List the 5 major subsystems of the Linux kernel and briefly describe each one's responsibility.
3. Why is a USB flash drive handled by a USB module, yet it appears as a block device in `/dev`?

## Practical Linux Exercises
### Exercise 1: Inspecting Devices on Your System
- **Objective:** Observe char, block, and network devices on a live Linux system.
- **Steps:**
  1. Run `ls -l /dev/tty* | head -n 10` — notice the `c` at the start of the permissions (character device).
  2. Run `ls -l /dev/sd* /dev/nvme* 2>/dev/null` — notice the `b` at the start of the permissions (block device).
  3. Run `ip link show` (or `ifconfig -a`) — notice network interfaces like `lo` and `eth0`/`wlan0` have no `/dev/` path.
  4. Run `lsmod | head -n 15` — observe currently loaded kernel modules.

## Solutions and Explanations
1. **Mechanism vs. Policy:** A keyboard driver (mechanism) reports raw key press/release scan codes. The desktop environment or shell (policy) decides whether `Ctrl+C` copies text or kills a process.
2. **5 Subsystems:** Process Management (scheduling, IPC), Memory Management (virtual memory), Filesystems (VFS, ext3/ext4), Device Control (drivers), Networking (sockets, packets, routing).
3. **USB Flash Drive:** USB is the *bus/transport* layer, while Block is the *device class* exposed to the VFS. The USB storage driver bridges the USB subsystem and the block subsystem.
