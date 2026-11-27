# Chapter 17 Interview Preparation — Network Drivers

## Beginner Questions (with detailed answers)

1. **Why don't Linux network interfaces have device files in `/dev` like `/dev/eth0`?**
   - **Answer:** Network interfaces do not fit the Unix "everything is a file" byte-stream model. Hundreds of user-space sockets can be multiplexed over a single physical NIC simultaneously, and packets arrive asynchronously from the network rather than in response to `read()`/`write()` calls. Therefore, network interfaces live in their own namespace (`net_device`) and are accessed indirectly via sockets.

2. **What is `struct net_device`, and how do you allocate and register it?**
   - **Answer:** `struct net_device` represents a network interface in the kernel. You dynamically allocate it with `alloc_netdev()` (or `alloc_etherdev()` for Ethernet), initialize its fields/`netdev_ops`, and register it with `register_netdev()`. On unload, you call `unregister_netdev()` followed by `free_netdev()`.

3. **What is `struct sk_buff`?**
   - **Answer:** `sk_buff` (Socket Buffer) is the kernel's packet container. It uses four pointers (`head`, `data`, `tail`, `end`) to allow protocol layers to prepend (`skb_push`) or strip (`skb_pull`) headers in $O(1)$ time without copying the packet payload.

---

## Intermediate Questions (with detailed answers)

4. **Explain the difference between `netif_start_queue()`, `netif_stop_queue()`, and `netif_wake_queue()`.**
   - **Answer:**
     - `netif_start_queue(dev)`: Called in `open()` to tell the kernel the driver is ready to accept packets in `hard_start_xmit()`.
     - `netif_stop_queue(dev)`: Called in `stop()` or in `hard_start_xmit()` when the hardware TX ring is full, pausing packet delivery.
     - `netif_wake_queue(dev)`: Called in the TX-complete interrupt handler once space frees up in the TX ring, resuming packet delivery.

5. **Why does a network driver call `skb_reserve(skb, 2)` before copying an Ethernet frame?**
   - **Answer:** An Ethernet header is 14 bytes. Reserving 2 bytes before the 14-byte Ethernet header places the IP header at offset `2 + 14 = 16` bytes, aligning it on a 16-byte boundary for optimal CPU memory access.

6. **What is the difference between `dev_kfree_skb()` and `dev_kfree_skb_irq()`?**
   - **Answer:** `dev_kfree_skb()` is used in normal (non-interrupt) context, whereas `dev_kfree_skb_irq()` must be used inside an interrupt handler (it defers actual freeing to `NET_TX_SOFTIRQ` if needed, avoiding sleeping or locking issues in hard IRQ context).

---

## Advanced Questions (with detailed answers)

7. **What is NAPI, and how does it prevent receive livelock?**
   - **Answer:** Under heavy network load, traditional interrupt-per-packet drivers spend 100% of CPU time servicing hard IRQs (receive livelock). **NAPI** (New API) solves this by disabling RX interrupts on the first packet and scheduling a `NET_RX_SOFTIRQ` via `netif_rx_schedule()` (`napi_schedule()`). The kernel then calls the driver's `poll()` method in batches up to a `budget`, delivering packets synchronously via `netif_receive_skb()`. Only when the RX ring is drained does `poll()` call `netif_rx_complete()` (`napi_complete_done()`) and re-enable RX interrupts.

8. **Why does NAPI's `poll()` call `netif_receive_skb()` instead of `netif_rx()`?**
   - **Answer:** `netif_rx()` enqueues packets onto a per-CPU backlog queue and raises `NET_RX_SOFTIRQ`. Because `poll()` is *already* executing inside `NET_RX_SOFTIRQ`, calling `netif_rx()` would add unnecessary queuing overhead. `netif_receive_skb()` passes the packet directly up the protocol stack.

---

## Scenario-Based Questions (with detailed answers)

9. **Scenario: Your network driver's `hard_start_xmit()` stops being called after a burst of traffic, and `dmesg` shows `NETDEV WATCHDOG: eth0: transmit timed out`. What happened?**
   - **Answer:** The driver called `netif_stop_queue(dev)` when the TX ring filled up, but either the TX-complete interrupt never fired (e.g., IRQ bug or missed interrupt) or the interrupt handler forgot to call `netif_wake_queue(dev)`. After `watchdog_timeo` jiffies, the kernel watchdog triggered `tx_timeout()`.

10. **Scenario: `ping` works on your new driver, but `ifconfig` shows `RX packets:0` and `TX packets:0`. Why?**
    - **Answer:** The driver is not updating `priv->stats.rx_packets` / `tx_packets` (and `rx_bytes` / `tx_bytes`) in its RX and TX paths, or `get_stats()` is not returning the updated `struct net_device_stats *`.

---

## Common Misconceptions to Avoid
- **Misconception:** `register_netdev()` brings the interface UP. *(Reality: `open()` does, when userspace runs `ip link set up`.)*
- **Misconception:** `sk_buff` copies data at every TCP/IP layer. *(Reality: It uses `skb_push`/`skb_pull` on pre-allocated headroom.)*

## Key Points Interviewers Test
- `sk_buff` pointer arithmetic (`head`, `data`, `tail`, `end`).
- NAPI vs. traditional `netif_rx()` interrupt handling.
- TX queue flow control (`netif_stop_queue` / `netif_wake_queue`).
- Proper `sk_buff` freeing in IRQ vs. non-IRQ context.
