# Chapter 1 Quick Revision Sheet — An Introduction to Device Drivers

## Key Definitions
- **Device Driver:** Modular kernel code that hides hardware details and exposes a standard interface.
- **Mechanism vs. Policy:** *What* the hardware can do (driver) vs. *how* it is used (user space).
- **Loadable Kernel Module (LKM):** `.ko` object file dynamically linked into a running kernel.
- **VFS (Virtual File System):** Kernel layer abstracting filesystems and `/dev` device nodes.

## Important Commands
- `insmod <module.ko>` — Load a module into the kernel.
- `rmmod <module>` — Unload a module from the kernel.
- `lsmod` — List currently loaded kernel modules.
- `ls -l /dev` — View character (`c`) and block (`b`) device nodes.

## Three Device Classes
1. **Char:** Byte stream, `/dev` node, `open/read/write`.
2. **Block:** Fixed blocks, `/dev` node, hosts filesystems.
3. **Network:** Packets, no `/dev` node, named interface (`eth0`).

## Common Interview Points
- Always distinguish **mechanism** (kernel) from **policy** (user space).
- Never trust user-space input; always zero-initialize kernel buffers before returning to user space.
- Linux kernel is **GPLv2**; mainline drivers must be GPL-compatible.
