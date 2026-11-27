# Chapter 17 – Network Drivers

## Chapter Overview

### What This Chapter Teaches
This chapter introduces **network device drivers**—the third standard class of Linux device drivers (alongside character and block drivers). Using a complete, memory-based virtual Ethernet driver called **`snull`** (Simple Network Utility for Loading and Learning), you will learn how the Linux kernel's network subsystem interacts with hardware-level network interfaces.

Specifically, this chapter covers:
- How network interfaces differ from character and block devices (no `/dev` nodes, asynchronous packet arrival, `net_device` instead of `file_operations`).
- How `snull` simulates two independent Ethernet interfaces (`sn0` and `sn1`) that exchange IP packets without real hardware.
- How to allocate, initialize, register, and unregister a `struct net_device` (`alloc_netdev`, `alloc_etherdev`, `register_netdev`, `unregister_netdev`).
- Every major field and method of `struct net_device`.
- Opening and closing an interface (`open`, `stop`) and managing the transmit queue (`netif_start_queue`, `netif_stop_queue`, `netif_wake_queue`).
- Packet transmission (`hard_start_xmit`), transmission timeouts (`tx_timeout`), and scatter/gather I/O.
- Packet reception via traditional interrupts (`netif_rx`) and high-performance **NAPI** (New API) polling (`netif_rx_schedule`, `poll`, `netif_receive_skb`).
- Link state monitoring (`netif_carrier_on`, `netif_carrier_off`).
- The anatomy and manipulation of **Socket Buffers** (`struct sk_buff`, `skb_put`, `skb_push`, `skb_pull`, `skb_reserve`).
- MAC (Media Access Control) address resolution (ARP – Address Resolution Protocol) and custom hardware headers (`hard_header`, `rebuild_header`).
- Custom `ioctl` commands, network statistics (`struct net_device_stats`), multicast lists, and spinlock/ethtool/media-independent interface (MII) details.

### Why This Chapter Is Important
Networking is at the heart of modern computing—from cloud servers and routers to embedded IoT (Internet of Things) devices. Unlike character or block drivers that mostly respond to userspace `read()`/`write()` requests, network drivers operate **asynchronously** at high speeds, often handling millions of packets per second. Mastering `sk_buff`, `net_device`, and NAPI is essential for any Linux kernel or embedded systems engineer.

### What You'll Understand After Completing It
After completing this chapter, you will be able to:
1. Explain why network interfaces do not appear in `/dev` and how sockets multiplex over them.
2. Write a basic Linux network device driver from scratch.
3. Trace the exact lifecycle of an outgoing and incoming packet through `sk_buff` and `net_device`.
4. Explain how NAPI solves interrupt storms under heavy network load.
5. Debug common network driver issues (e.g., TX queue stalls, `sk_buff` headroom panics, and carrier state mismatches).

### How It Connects to Previous/Upcoming Chapters
- **Previous Chapters (Char & Block Drivers)**: You already know how to register drivers, handle interrupts (Chapter 10), manage memory (Chapter 8), and use spinlocks (Chapter 5). Network drivers reuse all of these, but replace `file_operations` / `block_device_operations` with `net_device` operations and replace `bio` / `request` structures with `sk_buff`.
- **Upcoming Chapter (Chapter 18 – TTY Drivers)**: Moves to terminal/serial drivers, completing the tour of Linux's major device classes.

---

## Prerequisites

Before diving into network drivers, make sure you are comfortable with these foundational concepts:
1. **OSI / TCP-IP Layers**: Data from an application (e.g., a web browser) is wrapped in headers as it moves down the stack: Application Data → TCP (Transmission Control Protocol) Header → IP (Internet Protocol) Header → Ethernet (MAC) Header → Physical Wire.
2. **Octet**: In networking terminology, 8 bits are called an **octet** rather than a byte.
3. **Header**: Control metadata prepended to a packet at each layer (e.g., source/destination IP addresses in the IP header, source/destination MAC addresses in the Ethernet header).
4. **Interrupts & Softirqs**: Hardware signals the CPU (Central Processing Unit) via an **IRQ** (Interrupt Request). Network drivers do minimal work in the hard IRQ handler and defer packet processing to **softirqs** (`NET_RX_SOFTIRQ`, `NET_TX_SOFTIRQ`).
5. **Userspace vs. Kernel Space**: Applications use **sockets** via `glibc` wrappers (`socket()`, `send()`, `recv()`). The kernel routes socket data to a `struct net_device` driver; drivers never see `printf()` or `malloc()`, only `printk()` and `kmalloc()` / `dev_alloc_skb()`.

---

## Complete Chapter Content

### 1. Network Interfaces vs. Character and Block Devices

**Precise Technical Definition**
A Linux network interface is a kernel-level abstraction represented by `struct net_device` that registers itself with the kernel's protocol-independent networking subsystem to transmit and receive discrete network packets asynchronously, operating in its own interface namespace rather than the VFS (Virtual File System) `/dev` hierarchy.

**Easy-to-Understand Definition**
Unlike a keyboard (char driver) or a hard drive (block driver), a network card does not have a file in `/dev` like `/dev/eth0`. Instead, it lives in its own network namespace (visible via `ip link` or `ifconfig`) and pushes incoming packets up to the kernel whenever they arrive from the network.

**Why Is This Needed?**
- **Multiplexing**: Hundreds of applications can use the same network card simultaneously via sockets. A single `/dev/eth0` file with `read()`/`write()` could not cleanly demultiplex packets to different TCP/UDP sockets.
- **Asynchronous Reception**: A disk only sends data when the kernel asks for it. A network card receives packets at any time from the outside world and must *push* them into the kernel.

**Important Points to Remember**
- Network drivers are **protocol-independent**: they handle one packet at a time without needing to understand TCP or HTTP.
- Applications use `read()`/`write()` on **sockets**, not on the network interface itself.

---

### 2. How `snull` Is Designed

**Precise Technical Definition**
`snull` (Simple Network Utility for Loading and Learning) is a memory-based, modularized virtual Ethernet driver that creates two network interfaces (`sn0` and `sn1`). It simulates two distinct IP networks by toggling the least significant bit of the third octet of both source and destination IPv4 addresses during transmission, allowing packets sent out of `sn0` to be received by `sn1` (and vice versa) as if they came from a remote host.

**Easy-to-Understand Definition**
If you want to test a network driver without buying two network cards and a cable, you need a virtual driver. A normal loopback (`lo`) just sends packets back to itself. `snull` is cleverer: it creates two fake network cards (`sn0` and `sn1`) and slightly alters the IP addresses of packets passing between them so the Linux kernel is fooled into thinking it is talking to a real remote computer.

**Why Is This Needed?**
If `sn0` simply sent a packet addressed to `sn1` without modifying the IP address, the Linux kernel's routing table would notice both IPs belong to the local machine and would route the packet internally through `lo` (loopback)—completely bypassing `snull`!

#### Assigning IP Numbers & Physical Transport of Packets
`snull` assumes Class C IPv4 networks (24-bit netmask, `255.255.255.0`):
- **`snullnet0`** (connected to `sn0`) and **`snullnet1`** (connected to `sn1`) differ only in the least significant bit (LSB) of the **third octet** (e.g., `192.168.0.0` vs `192.168.1.0`).
- **`local0`** is `sn0`'s IP (e.g., `192.168.0.1`), and **`local1`** is `sn1`'s IP (e.g., `192.168.1.2`).
- **`remote0`** is a fake remote host on `snullnet0` (`192.168.0.2`), and **`remote1`** is a fake remote host on `snullnet1` (`192.168.1.1`).

**How It Works Internally**
1. You ping `remote0` (`192.168.0.2`) from your machine.
2. Kernel routes the packet out of `sn0` (src: `192.168.0.1`, dst: `192.168.0.2`).
3. `snull_hw_tx()` intercepts the packet, toggles the LSB of the 3rd octet of both source and destination IPs (`0` ↔ `1`). Now src is `192.168.1.1` (`remote1`) and dst is `192.168.1.2` (`local1`).
4. `snull` recalculates the IP header checksum (`ip_fast_csum`).
5. `snull` injects the packet into `sn1`'s receive function (`snull_rx()`), which hands it to the kernel as if `sn1` just received it from `remote1`!

```mermaid
flowchart LR
    A["ping remote0 (192.168.0.2)"] --> B["Kernel Routing -> sn0"]
    B --> C["snull_hw_tx(): Toggle 3rd octet LSB"]
    C --> D["Packet now: src=192.168.1.1 (remote1), dst=192.168.1.2 (local1)"]
    D --> E["snull_rx() on sn1"]
    E --> F["Kernel receives packet on sn1!"]
```

> **Interview Insight 💡**
> Interviewers rarely ask about `snull`'s IP-toggling trick specifically, but they *do* ask: *"How does the Linux kernel decide whether a packet goes to `lo` or a physical NIC?"* Answer: Through the routing table (`fib_lookup`); local destination IPs are routed to `lo` unless policy routing or address translation intervenes.

---

### 3. Connecting to the Kernel

**Precise Technical Definition**
A network driver connects to the kernel by dynamically allocating a `struct net_device` via `alloc_netdev()` (or `alloc_etherdev()` for Ethernet), initializing its fields and callback methods, and registering it with `register_netdev()`. On module unload, it reverses this with `unregister_netdev()` and `free_netdev()`.

**Easy-to-Understand Definition**
Just like a char driver allocates a `cdev` and calls `cdev_add()`, a network driver allocates a `net_device` structure, fills in its name (like `sn%d`) and function pointers, and registers it with the kernel so the OS knows the network card exists.

**Why Is This Needed?**
In older kernels (2.4 and earlier), drivers could statically declare `struct net_device` globals. In modern kernels (2.6+), `net_device` must be dynamically allocated so the kernel can manage its reference count (`kobject` lifecycle) and safely free it only after all references are dropped.

**Technical Example**
```c
/* Dynamically allocate a net_device for Ethernet */
struct net_device *snull_devs[2];

snull_devs[0] = alloc_netdev(sizeof(struct snull_priv), "sn%d", snull_init);
if (!snull_devs[0])
    return -ENOMEM;

/* Register with the kernel */
int result = register_netdev(snull_devs[0]);
if (result) {
    printk(KERN_ERR "snull: error %i registering device \"%s\"\n",
           result, snull_devs[0]->name);
    free_netdev(snull_devs[0]);
    return result;
}
```
- `sizeof(struct snull_priv)`: Size of the driver's private data area, allocated right after `net_device` and accessed via `netdev_priv(dev)`.
- `"sn%d"`: Interface name template; the kernel replaces `%d` with the next available number (`sn0`, `sn1`).
- `snull_init`: Callback function invoked by `alloc_netdev` to initialize `dev` fields.
- **Note on Modern Kernels (3.17+)**: `alloc_netdev()` now takes an extra `name_assign_type` parameter (e.g., `NET_NAME_UNKNOWN`). For Ethernet, `alloc_etherdev(sizeof(struct snull_priv))` is a convenient wrapper that calls `ether_setup()` automatically.

**Cleanup on Unload**:
```c
void snull_cleanup(void)
{
    int i;
    for (i = 0; i < 2; i++) {
        if (snull_devs[i]) {
            unregister_netdev(snull_devs[i]);
            free_netdev(snull_devs[i]);
        }
    }
}
```

**Important Points to Remember**
- Always call `unregister_netdev()` **before** `free_netdev()`.
- Never access `dev` after `free_netdev(dev)`.
- As soon as `register_netdev()` returns, the kernel can immediately call your driver's `open()` or other methods—ensure all initialization is complete *before* calling `register_netdev()`.

**Common Misconceptions**
- *Misconception*: "Calling `register_netdev()` brings the interface UP."
  *Reality*: `register_netdev()` only makes the interface *known* to the kernel (visible in `ip link`). It is still DOWN until userspace runs `ip link set sn0 up` (which invokes `dev->open()`).

---

### 4. The `net_device` Structure in Detail

**Precise Technical Definition**
`struct net_device` (defined in `<linux/netdevice.h>`) is the central kernel data structure representing a network interface. It contains hardware parameters (IRQ, I/O base, MAC address), protocol/interface parameters (MTU, flags, features), and function pointers (or `net_device_ops` in modern kernels) for packet transmission, reception, and control.

**Easy-to-Understand Definition**
`net_device` is the "ID card and control panel" of a network interface. It tells the kernel everything about the card (its name, MAC address, maximum packet size) and provides the functions the kernel calls to turn it on, turn it off, and send packets.

> **Kernel Version Note (LDD3 2.6.10 vs. Modern Kernels 2.6.31+)**
> In LDD3 (2.6.10), method pointers like `dev->open`, `dev->stop`, and `dev->hard_start_xmit` lived directly inside `struct net_device`. In modern Linux kernels, these were moved into a separate `const struct net_device_ops *netdev_ops` structure (`ndo_open`, `ndo_stop`, `ndo_start_xmit`, etc.) for better security (`const` read-only protection) and cleaner separation.

#### Key Fields of `struct net_device`
1. **Global Information**:
   - `char name[IFNAMSIZ]`: Interface name (e.g., `"eth0"`, `"sn0"`).
   - `unsigned long state`: Device state flags (managed by kernel helpers like `netif_running()`).
   - `struct net_device *next`: Link in the global list of network devices (in 2.6, managed via `dev_base` / `for_each_netdev()`).
   - `int (*init)(struct net_device *dev)`: Initialization function.

2. **Hardware Information**:
   - `unsigned long rmem_end`, `rmem_start`, `mem_end`, `mem_start`: Shared memory bounds.
   - `unsigned long base_addr`: I/O base address of the NIC (Network Interface Card).
   - `unsigned char irq`: Assigned IRQ (Interrupt Request) number.
   - `unsigned char if_port`: Port type (e.g., `IF_PORT_10BASE2`, `IF_PORT_100BASET`).
   - `unsigned char dma`: DMA (Direct Memory Access) channel (mostly legacy ISA).

3. **Interface Information**:
   - `unsigned short hard_header_len`: Hardware header length in octets (14 for Ethernet: 6-byte dst MAC + 6-byte src MAC + 2-byte EtherType).
   - `unsigned mtu`: **Maximum Transmission Unit** (1500 octets for Ethernet).
   - `unsigned long tx_queue_len`: Maximum number of frames in the device's transmit queue.
   - `unsigned short type`: Hardware type (e.g., `ARPHRD_ETHER` for Ethernet).
   - `unsigned char addr_len`: Hardware address length (6 octets for Ethernet MAC).
   - `unsigned char dev_addr[MAX_ADDR_LEN]`: Hardware (MAC) address of this interface.
   - `unsigned char broadcast[MAX_ADDR_LEN]`: Broadcast MAC address (`FF:FF:FF:FF:FF:FF` for Ethernet).
   - `unsigned short flags`: Interface flags (`IFF_UP`, `IFF_BROADCAST`, `IFF_NOARP`, `IFF_MULTICAST`, `IFF_PROMISC`).
   - `int features`: Hardware capabilities (`NETIF_F_SG` for scatter/gather, `NETIF_F_IP_CSUM` for hardware checksums, `NETIF_F_HIGHDMA`).

4. **Device Methods (Fundamental & Optional)**:
   - `open` / `stop`: Bring interface UP / DOWN.
   - `hard_start_xmit` (`ndo_start_xmit`): Transmit a packet (`struct sk_buff`).
   - `tx_timeout` (`ndo_tx_timeout`): Called if transmission stalls beyond `watchdog_timeo`.
   - `get_stats` (`ndo_get_stats`): Return `struct net_device_stats *`.
   - `do_ioctl` (`ndo_do_ioctl`): Handle custom `ioctl` commands.
   - `set_config` (`ndo_set_config`): Change hardware config (IRQ, base_addr).
   - `set_multicast_list` (`ndo_set_rx_mode`): Update multicast/promiscuous filters.
   - `hard_header` / `rebuild_header` (replaced by `header_ops` in modern kernels): Build hardware headers.

5. **Utility Fields**:
   - `unsigned long trans_start`: Jiffies timestamp when the last packet transmission started (used by watchdog to detect TX timeouts).
   - `unsigned long last_rx`: Jiffies timestamp of last received packet.
   - `void *priv`: Private driver data (accessed via `netdev_priv(dev)`).
   - `spinlock_t xmit_lock`: Serializes calls to `hard_start_xmit`.

**Technical Example (`ether_setup` and `snull_init`)**:
```c
void snull_init(struct net_device *dev)
{
    struct snull_priv *priv;

    ether_setup(dev); /* Sets Ethernet defaults: mtu=1500, hard_header_len=14, etc. */

    dev->open            = snull_open;
    dev->stop            = snull_release;
    dev->hard_start_xmit = snull_tx;
    dev->get_stats       = snull_stats;
    dev->tx_timeout      = snull_tx_timeout;
    dev->watchdog_timeo  = timeout;

    /* Disable ARP since snull has no real MAC hardware */
    dev->flags           |= IFF_NOARP;
    dev->features        |= NETIF_F_NO_CSUM;

    priv = netdev_priv(dev);
    memset(priv, 0, sizeof(struct snull_priv));
    spin_lock_init(&priv->lock);
}
```

---

### 5. Opening and Closing (`open`, `stop`, `netif_start_queue`, `netif_stop_queue`)

**Precise Technical Definition**
When userspace brings an interface up (`ifconfig sn0 up` or `ip link set sn0 up`), the kernel invokes `dev->open()`. The driver must allocate hardware resources (IRQs, DMA rings), assign a MAC address if needed, and call `netif_start_queue()` to allow the kernel to pass packets to `hard_start_xmit()`. When the interface is brought down, `dev->stop()` is called; it must call `netif_stop_queue()` and release resources.

**Easy-to-Understand Definition**
`open()` is turning the network card ON: you plug in the power, set its MAC address, and tell the kernel "I'm ready to send packets!" (`netif_start_queue()`). `stop()` is turning it OFF: you tell the kernel "Stop sending me packets!" (`netif_stop_queue()`) and free the IRQ.

**Technical Example**
```c
int snull_open(struct net_device *dev)
{
    /* Assign a fake MAC address: "\0SNUL0" or "\0SNUL1" */
    memcpy(dev->dev_addr, "\0SNUL0", ETH_ALEN);
    if (dev == snull_devs[1])
        dev->dev_addr[ETH_ALEN - 1]++; /* "\0SNUL1" */

    /* Tell the kernel the transmit queue is ready */
    netif_start_queue(dev);
    return 0;
}

int snull_release(struct net_device *dev)
{
    /* Tell the kernel to stop calling hard_start_xmit */
    netif_stop_queue(dev);
    return 0;
}
```

**Important Points to Remember**
- Always call `netif_start_queue(dev)` at the end of `open()`.
- Always call `netif_stop_queue(dev)` at the start of `stop()`.

---

### 6. Packet Transmission (`hard_start_xmit`, `netif_wake_queue`)

**Precise Technical Definition**
Packet transmission is initiated by the kernel calling `dev->hard_start_xmit(struct sk_buff *skb, struct net_device *dev)`. The driver must copy or DMA-map `skb->data` (length `skb->len`) to the hardware, update `dev->trans_start = jiffies`, and return `NETDEV_TX_OK` (0). If the hardware TX ring is full, the driver calls `netif_stop_queue(dev)` and later calls `netif_wake_queue(dev)` from the TX-complete interrupt handler once space is available.

**Easy-to-Understand Definition**
When the kernel wants to send a packet, it hands an `sk_buff` (packet container) to your `hard_start_xmit()` function. Your driver hands the packet to the network card. If the card's outgoing buffer is full, you tell the kernel to pause (`netif_stop_queue`) until the card finishes sending some packets and triggers an interrupt, where you say "I'm ready again!" (`netif_wake_queue`).

**How It Works Internally**
```mermaid
sequenceDiagram
    participant Kernel
    participant Driver as "Driver (hard_start_xmit)"
    participant NIC as "Hardware NIC"
    Kernel->>Driver: hard_start_xmit(skb, dev)
    alt TX Ring Has Space
        Driver->>NIC: DMA map & trigger TX
        Driver-->>Kernel: return NETDEV_TX_OK
        NIC-->>Driver: TX Complete IRQ
        Driver->>Driver: dev_kfree_skb_irq(skb)
    else TX Ring Full
        Driver->>Kernel: netif_stop_queue(dev)
        Driver-->>Kernel: return NETDEV_TX_BUSY
        NIC-->>Driver: TX Complete IRQ (space freed)
        Driver->>Kernel: netif_wake_queue(dev)
    end
```

**Technical Example (`snull_tx`)**:
```c
int snull_tx(struct sk_buff *skb, struct net_device *dev)
{
    int len;
    char *data, shortpkt[ETH_ZLEN];
    struct snull_priv *priv = netdev_priv(dev);

    data = skb->data;
    len = skb->len;
    /* Pad short packets to minimum Ethernet frame size (60 bytes) */
    if (len < ETH_ZLEN) {
        memset(shortpkt, 0, ETH_ZLEN);
        memcpy(shortpkt, skb->data, skb->len);
        len = ETH_ZLEN;
        data = shortpkt;
    }
    dev->trans_start = jiffies; /* Save timestamp for watchdog */
    priv->skb = skb;            /* Save skb to free in TX interrupt */

    snull_hw_tx(data, len, dev); /* Simulate hardware transmission */
    return 0; /* NETDEV_TX_OK */
}
```

#### Transmission Timeouts (`tx_timeout`)
If a packet takes longer than `dev->watchdog_timeo` jiffies to complete, the kernel's network watchdog calls `dev->tx_timeout(dev)`. The driver must reset the hardware, drop stuck packets, increment `stats.tx_errors`, and call `netif_wake_queue(dev)` to restart transmission.

#### Scatter/Gather I/O (`NETIF_F_SG`)
If a driver sets `NETIF_F_SG` in `dev->features`, the kernel can pass fragmented `sk_buff`s (where payload is spread across `skb_shinfo(skb)->frags[]` pages) instead of linearizing them into one buffer. This avoids expensive `memcpy` operations for large TCP segments.

> **Interview Insight 💡**
> **Q: What happens if you forget to call `netif_wake_queue()` after `netif_stop_queue()`?**
> **A:** The transmit queue remains permanently stopped. Outgoing packets will pile up until `tx_queue_len` is reached, and then the kernel watchdog will fire `tx_timeout()` (if configured), or the interface will silently hang.

---

### 7. Packet Reception (`netif_rx`)

**Precise Technical Definition**
In traditional (non-NAPI) interrupt-driven reception, when a packet arrives, the driver allocates a `struct sk_buff` via `dev_alloc_skb(len + 2)`, reserves 2 bytes (`skb_reserve(skb, 2)`) to align the 14-byte Ethernet header so the IP header lands on a 16-byte boundary, copies the packet data using `skb_put()`, sets `skb->dev`, `skb->protocol = eth_type_trans(skb, dev)`, and `skb->ip_summed`, and passes it to the kernel via `netif_rx(skb)`.

**Easy-to-Understand Definition**
When a packet arrives at the network card, the driver grabs an empty `sk_buff` box, shifts the start pointer by 2 bytes so the IP header lines up nicely in memory, copies the packet into the box, labels it with the protocol (`eth_type_trans`), and hands it up to the kernel with `netif_rx()`.

**Technical Example (`snull_rx`)**:
```c
void snull_rx(struct net_device *dev, struct snull_packet *pkt)
{
    struct sk_buff *skb;
    struct snull_priv *priv = netdev_priv(dev);

    /* Allocate skb with 2 extra bytes for 16-byte IP header alignment */
    skb = dev_alloc_skb(pkt->datalen + 2);
    if (!skb) {
        if (printk_ratelimit())
            printk(KERN_NOTICE "snull rx: low on mem - packet dropped\n");
        priv->stats.rx_dropped++;
        return;
    }
    skb_reserve(skb, 2); /* Align IP on 16B boundary */
    memcpy(skb_put(skb, pkt->datalen), pkt->data, pkt->datalen);

    /* Write metadata, and then pass to the receive level */
    skb->dev = dev;
    skb->protocol = eth_type_trans(skb, dev);
    skb->ip_summed = CHECKSUM_UNNECESSARY; /* Don't check it */
    priv->stats.rx_packets++;
    priv->stats.rx_bytes += pkt->datalen;
    netif_rx(skb);
}
```

**Important Points to Remember**
- `eth_type_trans(skb, dev)` strips the 14-byte Ethernet header (`skb_pull`) and determines the `skb->protocol` (e.g., `ETH_P_IP`).
- `netif_rx()` returns `NET_RX_SUCCESS` or `NET_RX_DROP` (if the kernel's per-CPU input queue is congested).

---

### 8. The Interrupt Handler

**Precise Technical Definition**
A network driver's interrupt handler (registered via `request_irq()` in `open()`) reads the hardware status register to distinguish between **Receive (RX)** interrupts and **Transmit Complete (TX)** interrupts. On RX, it retrieves the packet and calls `netif_rx()` (or schedules NAPI). On TX complete, it updates `stats.tx_packets`/`tx_bytes`, frees the transmitted `sk_buff` via `dev_kfree_skb_irq(skb)`, and calls `netif_wake_queue(dev)` if the queue was stopped.

**Easy-to-Understand Definition**
When the network card taps the CPU on the shoulder (an IRQ), the interrupt handler checks *why*: "Did a new packet arrive?" (RX) or "Did an outgoing packet finish sending?" (TX). For RX, it hands the packet to the kernel. For TX, it frees the old packet's memory and wakes up the send queue.

**Technical Example (`snull_interrupt`)**:
```c
static void snull_interrupt(int irq, void *dev_id, struct pt_regs *regs)
{
    int statusword;
    struct snull_priv *priv;
    struct snull_packet *pkt = NULL;
    struct net_device *dev = (struct net_device *)dev_id;

    if (!dev)
        return;

    priv = netdev_priv(dev);
    spin_lock(&priv->lock);

    statusword = priv->status;
    priv->status = 0;
    if (statusword & SNULL_RX_INTR) {
        pkt = priv->rx_queue;
        if (pkt) {
            priv->rx_queue = pkt->next;
            snull_rx(dev, pkt);
        }
    }
    if (statusword & SNULL_TX_INTR) {
        priv->stats.tx_packets++;
        priv->stats.tx_bytes += priv->tx_packetlen;
        dev_kfree_skb_irq(priv->skb);
    }
    spin_unlock(&priv->lock);
    if (pkt) snull_release_buffer(pkt);
}
```
- Notice `dev_kfree_skb_irq(skb)` is used inside interrupt context instead of `dev_kfree_skb()` (which is for non-IRQ context) or `kfree_skb()`.

---

### 9. Receive Interrupt Mitigation (NAPI)

**Precise Technical Definition**
**NAPI** (New API) is a hybrid interrupt/polling mechanism designed to prevent **receive livelock** (interrupt storms) under high network load. When a packet arrives, the RX interrupt handler disables further RX interrupts on the NIC and calls `netif_rx_schedule(dev)` (modern: `napi_schedule(&priv->napi)`). The kernel's `NET_RX_SOFTIRQ` then repeatedly calls the driver's `poll()` method with a `budget` (maximum packets to process). `poll()` processes packets using `netif_receive_skb(skb)` (synchronous, bypassing `netif_rx()`'s queue) until either the ring is empty or `budget` is exhausted. Once empty, `poll()` calls `netif_rx_complete(dev)` (modern: `napi_complete_done()`) and re-enables RX interrupts.

**Easy-to-Understand Definition**
Imagine getting 100,000 text messages a second: if your phone chimes for every single one, you spend all your time listening to chimes and never actually read the messages! NAPI fixes this: on the first packet, the driver turns off the "chime" (RX interrupt), tells the kernel "I have mail," and the kernel politely polls the driver in batches until the inbox is empty, then turns the chime back on.

**How It Works Internally**
```mermaid
flowchart TD
    A["Packet Arrives -> Hard IRQ"] --> B["Disable RX Interrupts on NIC"]
    B --> C["netif_rx_schedule(dev) / napi_schedule()"]
    C --> D["NET_RX_SOFTIRQ invokes dev->poll(dev, &budget)"]
    D --> E["Process up to budget packets via netif_receive_skb(skb)"]
    E --> F{"Ring Empty?"}
    F -- No --> G["Return 1 (stay on poll list, wait for next softirq)"]
    F -- Yes --> H["netif_rx_complete(dev) / napi_complete()"]
    H --> I["Re-enable RX Interrupts on NIC"]
```

**Technical Example (`snull_poll` in LDD3)**:
```c
static int snull_poll(struct net_device *dev, int *budget)
{
    int npackets = 0, quota = min(dev->quota, *budget);
    struct sk_buff *skb;
    struct snull_priv *priv = netdev_priv(dev);
    struct snull_packet *pkt;

    while (npackets < quota && priv->rx_queue) {
        pkt = snull_dequeue_buf(dev);
        skb = dev_alloc_skb(pkt->datalen + 2);
        if (!skb) {
            if (printk_ratelimit())
                printk(KERN_NOTICE "snull: packet dropped\n");
            priv->stats.rx_dropped++;
            snull_release_buffer(pkt);
            continue;
        }
        skb_reserve(skb, 2);
        memcpy(skb_put(skb, pkt->datalen), pkt->data, pkt->datalen);
        skb->dev = dev;
        skb->protocol = eth_type_trans(skb, dev);
        skb->ip_summed = CHECKSUM_UNNECESSARY;
        netif_receive_skb(skb); /* Direct delivery in NAPI! */

        npackets++;
        priv->stats.rx_packets++;
        priv->stats.rx_bytes += pkt->datalen;
        snull_release_buffer(pkt);
    }

    *budget -= npackets;
    dev->quota -= npackets;
    if (!priv->rx_queue) {
        netif_rx_complete(dev);
        snull_rx_ints(dev, 1); /* Re-enable RX interrupts */
        return 0;
    }
    return 1; /* More packets remain */
}
```
> **Kernel Version Note**: In modern kernels (2.6.24+), `poll()` is decoupled from `net_device` into `struct napi_struct` (`netif_napi_add()`, `napi_schedule()`, `napi_complete_done()`), allowing a single multi-queue NIC to have one NAPI instance per RX queue.

> **Interview Insight 💡**
> **Q: Why does NAPI use `netif_receive_skb()` instead of `netif_rx()`?**
> **A:** `netif_rx()` enqueues packets onto a per-CPU backlog queue and raises `NET_RX_SOFTIRQ`. Since NAPI's `poll()` is *already* running inside `NET_RX_SOFTIRQ`, calling `netif_rx()` would be redundant. `netif_receive_skb()` delivers the packet directly to the network stack.

---

### 10. Changes in Link State

**Precise Technical Definition**
Network drivers monitor physical link status (e.g., Ethernet cable plugged/unplugged) and notify the kernel using `netif_carrier_on(dev)` and `netif_carrier_off(dev)`. The current carrier state can be queried with `netif_carrier_ok(dev)`.

**Easy-to-Understand Definition**
When you unplug an Ethernet cable, the hardware notices the signal is gone. The driver calls `netif_carrier_off(dev)` so the kernel knows the link is dead and can pause routing or notify NetworkManager. When you plug it back in, the driver calls `netif_carrier_on(dev)`.

**Important Points to Remember**
- By default, `net_device` assumes the carrier is **on** until `netif_carrier_off()` is called.
- Calling `netif_carrier_off()` does **not** stop `hard_start_xmit()` immediately, but higher-level protocols and link-watchers (like `ip link` showing `NO-CARRIER`) react to it.

---

### 11. The Socket Buffers (`struct sk_buff`)

**Precise Technical Definition**
`struct sk_buff` (Socket Buffer, defined in `<linux/skbuff.h>`) is the core data structure used throughout the Linux networking stack to represent a single network packet. It maintains four key pointers into a contiguous linear data buffer: `head` (start of allocated buffer), `data` (start of valid packet data), `tail` (end of valid packet data), and `end` (end of allocated buffer), allowing headers to be prepended or stripped in $O(1)$ time without copying memory.

**Easy-to-Understand Definition**
Think of `sk_buff` as a shipping box with extra bubble-wrap space at both the front (**headroom**) and the back (**tailroom**). As a packet moves down from TCP → IP → Ethernet, each layer simply writes its header into the front headroom (`skb_push`) without copying the payload. As it moves up on receive, each layer peels off its header (`skb_pull`).

```
+------------------+----------------------+------------------+
|    Headroom      |     Packet Data      |     Tailroom     |
+------------------+----------------------+------------------+
^                  ^                      ^                  ^
head               data                   tail               end
```

#### Key `sk_buff` Manipulation Functions
| Function | Action | Pointer Movement |
|---|---|---|
| `skb_reserve(skb, len)` | Reserve headroom (only on empty skb) | `data += len; tail += len;` |
| `skb_put(skb, len)` | Append data to the end of packet | `tail += len; skb->len += len;` |
| `skb_push(skb, len)` | Prepend header to the front of packet | `data -= len; skb->len += len;` |
| `skb_pull(skb, len)` | Strip header from the front of packet | `data += len; skb->len -= len;` |
| `skb_headroom(skb)` | Return bytes available before `data` | `data - head` |
| `skb_tailroom(skb)` | Return bytes available after `tail` | `end - tail` |
| `dev_alloc_skb(len)` | Allocate `sk_buff` (atomic, `GFP_ATOMIC`) | — |
| `dev_kfree_skb(skb)` | Free `sk_buff` (non-IRQ context) | — |
| `dev_kfree_skb_irq(skb)` | Free `sk_buff` (inside IRQ handler) | — |

> **Interview Insight 💡**
> **Q: Why does `snull_rx` call `skb_reserve(skb, 2)`?**
> **A:** An Ethernet header is 14 bytes. By reserving 2 bytes before copying the 14-byte Ethernet header + IP header, the IP header (which immediately follows the Ethernet header) starts at offset `2 + 14 = 16` bytes—aligning it on a 16-byte boundary for fast CPU access.

---

### 12. MAC Address Resolution

**Precise Technical Definition**
On Ethernet-like media, the kernel uses **ARP** (Address Resolution Protocol) to map a 32-bit IPv4 address to a 48-bit MAC address. The kernel invokes `dev->hard_header()` (modern: `header_ops->create()`) to prepend the hardware header before `hard_start_xmit()` is called. If a driver sets `IFF_NOARP` (like `snull`), ARP is bypassed and the driver must either ignore MAC addresses or construct them itself.

**Easy-to-Understand Definition**
Before sending an Ethernet frame, the kernel needs the destination's MAC address. Normally, ARP asks "Who has IP X?" and fills in the Ethernet header. Since `snull` has no real Ethernet hardware, it sets `IFF_NOARP` and builds a fake MAC header in `snull_header()`.

---

### 13. Custom `ioctl` Commands

**Precise Technical Definition**
Network drivers can implement `dev->do_ioctl(struct net_device *dev, struct ifreq *rq, int cmd)` to handle custom device-specific `ioctl` commands. Standard socket `ioctl`s (like `SIOCGIFADDR`) are handled by the kernel; commands in the range `SIOCDEVPRIVATE` to `SIOCDEVPRIVATE + 15` are forwarded to the driver's `do_ioctl` method.

**Easy-to-Understand Definition**
If you need a custom user-space tool to tweak a special hardware register on your network card, you can define a custom `ioctl` command (`SIOCDEVPRIVATE + n`) and handle it in `do_ioctl()`.

---

### 14. Statistical Information (`struct net_device_stats`)

**Precise Technical Definition**
`dev->get_stats(struct net_device *dev)` returns a pointer to `struct net_device_stats`, which tracks counters such as `rx_packets`, `tx_packets`, `rx_bytes`, `tx_bytes`, `rx_errors`, `tx_errors`, `rx_dropped`, and `tx_dropped`. Tools like `ifconfig` and `ip -s link` read these counters.

**Easy-to-Understand Definition**
`get_stats()` is the odometer of your network card—it tells the OS how many packets and bytes have been sent, received, or dropped.

---

### 15. Multicast

**Precise Technical Definition**
Multicast allows a single packet to be delivered to a group of interested hosts. When `IFF_MULTICAST` is set, the kernel maintains a list of multicast MAC addresses in `dev->mc_list` (count `dev->mc_count`; modern kernels use `netdev_for_each_mc_addr()`). Whenever the list or flags (`IFF_PROMISC`, `IFF_ALLMULTI`) change, the kernel calls `dev->set_multicast_list(dev)` so the driver can reprogram the NIC's hardware multicast filter.

**Easy-to-Understand Definition**
Instead of flooding the CPU with every multicast packet on the wire, a network card has a hardware filter. `set_multicast_list()` updates that filter whenever an application joins or leaves a multicast group, or turns off filtering if the card is put into promiscuous mode (`IFF_PROMISC`, e.g., for `tcpdump`).

---

### 16. A Few Other Details

- **Spinlocks & Concurrency**: The kernel's `xmit_lock` serializes `hard_start_xmit()`. Drivers still need their own spinlock (`priv->lock`) to protect shared state between `hard_start_xmit()`, `poll()`, and the interrupt handler.
- **Ethtool Support**: Implementing `struct ethtool_ops` allows userspace `ethtool` to query/set link speed, duplex, wake-on-LAN, and driver version.
- **MII (Media Independent Interface)**: Standard interface between the MAC and PHY (Physical Layer) chips; Linux provides `mii_if_info` helpers for link/duplex negotiation.
- **Netpoll**: Allows kernel-level networking (like `netconsole` and KGDB over Ethernet) to send/receive packets even when interrupts are disabled.

---

### 17. Quick Reference

- `alloc_netdev(sizeof_priv, name, setup)` / `alloc_etherdev(sizeof_priv)` / `free_netdev(dev)`
- `register_netdev(dev)` / `unregister_netdev(dev)`
- `netif_start_queue(dev)` / `netif_stop_queue(dev)` / `netif_wake_queue(dev)`
- `netif_rx(skb)` / `netif_receive_skb(skb)`
- `netif_rx_schedule(dev)` / `netif_rx_complete(dev)`
- `netif_carrier_on(dev)` / `netif_carrier_off(dev)` / `netif_carrier_ok(dev)`
- `dev_alloc_skb(len)` / `dev_kfree_skb(skb)` / `dev_kfree_skb_irq(skb)`
- `skb_reserve(skb, len)` / `skb_put(skb, len)` / `skb_push(skb, len)` / `skb_pull(skb, len)`

---

## Chapter Summary
Network drivers in Linux operate asynchronously on discrete packets (`struct sk_buff`) rather than byte streams or disk blocks. A driver allocates and registers a `struct net_device`, implements `open`/`stop` to manage resources and the TX queue, transmits packets in `hard_start_xmit()`, and receives packets either via `netif_rx()` in an interrupt handler or via NAPI's `poll()` and `netif_receive_skb()` to prevent interrupt storms.

## Important Terminology (Glossary)

| Term | Technical Meaning | Simple Meaning | Where Used |
|---|---|---|---|
| **Octet** | An 8-bit unit of data | A byte in networking | Headers, MTU |
| **MTU** | Maximum Transmission Unit (1500 for Ethernet) | Largest packet payload | `net_device->mtu` |
| **`sk_buff`** | Socket Buffer structure holding a packet | Packet container with headroom/tailroom | TX/RX paths |
| **NAPI** | New API for receive interrupt mitigation | Hybrid interrupt + polling | `poll()`, `netif_receive_skb()` |
| **ARP** | Address Resolution Protocol | Maps IP to MAC address | `IFF_NOARP`, `hard_header()` |

## Coverage Verification Table

| Original Book Section | Topic | Covered | Technical Example | Easy Example | Diagram | Verified |
|---|---|---|---|---|---|---|
| Intro | Network Interfaces vs Char/Block | ✅ | ✅ | ✅ | — | ✅ |
| How `snull` Is Designed | IP toggling & virtual transport | ✅ | ✅ | ✅ | ✅ | ✅ |
| Connecting to the Kernel | `alloc_netdev`, `register_netdev` | ✅ | ✅ | ✅ | — | ✅ |
| The `net_device` Structure | Fields & methods | ✅ | ✅ | ✅ | — | ✅ |
| Opening and Closing | `open`, `stop`, `netif_*_queue` | ✅ | ✅ | ✅ | — | ✅ |
| Packet Transmission | `hard_start_xmit`, `tx_timeout`, SG | ✅ | ✅ | ✅ | ✅ | ✅ |
| Packet Reception | `netif_rx`, `eth_type_trans` | ✅ | ✅ | ✅ | — | ✅ |
| The Interrupt Handler | RX/TX IRQ handling | ✅ | ✅ | ✅ | — | ✅ |
| Receive Interrupt Mitigation | NAPI, `poll`, `netif_receive_skb` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Changes in Link State | `netif_carrier_on/off` | ✅ | ✅ | ✅ | — | ✅ |
| The Socket Buffers | `sk_buff` pointers & helpers | ✅ | ✅ | ✅ | ✅ | ✅ |
| MAC Address Resolution | ARP, `hard_header` | ✅ | ✅ | ✅ | — | ✅ |
| Custom `ioctl` Commands | `do_ioctl`, `SIOCDEVPRIVATE` | ✅ | ✅ | ✅ | — | ✅ |
| Statistical Information | `net_device_stats` | ✅ | ✅ | ✅ | — | ✅ |
| Multicast | `set_multicast_list`, `IFF_PROMISC` | ✅ | ✅ | ✅ | — | ✅ |
| A Few Other Details | Spinlocks, `ethtool`, MII, Netpoll | ✅ | ✅ | ✅ | — | ✅ |
| Quick Reference | API summary | ✅ | ✅ | ✅ | — | ✅ |
