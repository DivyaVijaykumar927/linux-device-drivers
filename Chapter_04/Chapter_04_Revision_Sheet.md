# Chapter 4 Quick Revision Sheet — Debugging Techniques

## Key Definitions (One-Liners)
- **`printk()`**: Kernel's ring-buffer formatted logging function; safe in interrupt context.
- **`console_loglevel`**: Integer threshold; messages with `level < console_loglevel` print to console.
- **Oops**: Kernel fault report on an invalid kernel-mode exception (prints registers, `EIP`/`RIP`, call trace).
- **`seq_file`**: Kernel iterator API (`start`, `next`, `stop`, `show`) for safe multi-page `/proc` files.
- **`strace`**: Userspace tool (`ptrace`-based) that logs every system call, argument, and return value.
- **Magic SysRq**: Emergency kernel hotkeys (`Alt + SysRq + <key>`) to inspect or safely reboot a hung system.

## Important APIs & Macros
| Name | Purpose | Notes |
| :--- | :--- | :--- |
| `printk(KERN_LEVEL "fmt", ...)` | Log kernel message | No comma after `KERN_LEVEL`; needs `\n` |
| `printk_ratelimit()` | Throttle frequent logs | Returns non-zero if safe to print |
| `print_dev_t(buf, dev)` | Format `dev_t` | Safe across kernel versions |
| `seq_printf(m, "fmt", ...)` | Print inside `seq_file` `show()` | Handles page boundaries automatically |

## Important `CONFIG_*` Options
- `CONFIG_DEBUG_KERNEL`: Unlocks kernel debugging submenu.
- `CONFIG_DEBUG_SLAB`: Poison `0xa5` (uninit) and `0x6b` (freed) + redzones.
- `CONFIG_DEBUG_SPINLOCK` / `CONFIG_DEBUG_SPINLOCK_SLEEP`: Catch lock misuse and sleeping in atomic context.
- `CONFIG_KALLSYMS`: Symbol names in Oops backtraces.
- `CONFIG_DEBUG_INFO`: DWARF symbols for `gdb`.
- `CONFIG_MAGIC_SYSRQ`: Emergency system recovery hotkeys.

## Important Commands
```bash
echo 8 > /proc/sys/kernel/printk          # Show all kernel messages on console
dmesg                                     # View ring buffer without flushing
strace -e trace=open,read,write ./prog    # Trace syscalls
objdump -d -S my_mod.ko                   # Disassemble module with C source
gdb /path/to/vmlinux /proc/kcore          # Inspect live kernel memory (read-only)
```

## Chapter at a Glance
```mermaid
flowchart TD
    A["Chapter 4: Debugging Techniques"] --> B["Kernel Config<br/>(CONFIG_DEBUG_*)"]
    A --> C["Printing<br/>(printk, dmesg, ratelimit)"]
    A --> D["Querying<br/>(/proc, seq_file, ioctl)"]
    A --> E["Watching<br/>(strace)"]
    A --> F["System Faults<br/>(Oops, objdump, SysRq)"]
    A --> G["Debuggers<br/>(gdb, kdb, kgdb, UML)"]
```
