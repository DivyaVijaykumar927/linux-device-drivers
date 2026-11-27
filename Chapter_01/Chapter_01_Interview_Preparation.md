# Chapter 1 Interview Preparation — An Introduction to Device Drivers

## Beginner Questions

### 1. What is a Linux device driver, and what is its primary role?
**Answer:** A device driver is a modular piece of kernel code that acts as a "black box" between a specific hardware device and the rest of the operating system. It translates standardized, device-independent kernel calls (like `open`, `read`, `write`) into device-specific hardware operations, hiding the hardware's complexity from user-space applications.

### 2. What are the three main classes of devices in Linux?
**Answer:**
1. **Character (Char) devices:** Accessed as a stream of bytes (e.g., `/dev/ttyS0`, `/dev/console`).
2. **Block devices:** Store data in fixed-size blocks and can host filesystems (e.g., `/dev/sda`).
3. **Network interfaces:** Send and receive data packets (e.g., `eth0`, `lo`) and do **not** have a `/dev` filesystem node.

### 3. What is a Loadable Kernel Module (LKM)?
**Answer:** An LKM is an object file (`.ko`) containing kernel code that can be dynamically loaded into (`insmod`/`modprobe`) and removed from (`rmmod`) a running Linux kernel without rebooting.

---

## Intermediate Questions

### 4. Explain the Unix principle of "mechanism, not policy" in the context of device drivers.
**Answer:** **Mechanism** refers to *what* capabilities a device provides, while **policy** refers to *how* those capabilities are used. A device driver should only implement mechanism (exposing hardware features) and leave policy (permissions, formatting, user workflows) to user-space applications or higher kernel layers. For example, a disk driver exposes raw blocks (mechanism), while the filesystem and `mount` permissions decide how data is organized and who can access it (policy).

### 5. How does a block device differ from a character device in Linux?
**Answer:** Both appear as device nodes in `/dev`. However, a **block device** can host a filesystem and is managed by the kernel's block layer (with request queues and buffering), whereas a **char device** is accessed as a direct stream of bytes through `file_operations`. Note that in Linux, user-space programs can still read/write any number of bytes to a block device node—the kernel handles the block alignment internally.

### 6. Why do network interfaces not have `/dev` entries?
**Answer:** Network interfaces are packet-oriented rather than stream-oriented, and incoming packets are asynchronous events not tied to a single process's file descriptor. Instead of `read()`/`write()` on a `/dev` file, applications use the **socket** API, and the kernel's network subsystem routes packets to/from named interfaces like `eth0`.

---

## Advanced & Scenario-Based Questions

### 7. A junior developer writes a driver that allocates a 1 KB kernel buffer and copies it to user space without clearing it first. What is the security risk?
**Answer:** **Information leakage.** Uninitialized kernel memory may contain sensitive data left over from previous kernel operations or other processes (e.g., passwords, cryptographic keys). Driver writers must always zero-initialize memory (e.g., using `kzalloc()` or `memset()`) before copying it to user space.

### 8. Why can't you use standard C library (`glibc`) functions like `printf()` or `malloc()` inside a Linux device driver?
**Answer:** `glibc` is a user-space library that relies on system calls to talk to the kernel. Inside the kernel, there is no user-space C runtime. Instead, the kernel provides its own internal functions, such as `printk()` for logging and `kmalloc()`/`vmalloc()` for memory allocation.
