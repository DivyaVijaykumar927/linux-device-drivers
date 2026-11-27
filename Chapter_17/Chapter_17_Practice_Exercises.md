# Chapter 17 Practice Exercises — Network Drivers

## Conceptual Questions
1. Why does `snull` toggle the least significant bit of the third octet of IP addresses when passing packets between `sn0` and `sn1`?
2. What is the purpose of `ether_setup(dev)`? Name at least three `net_device` fields it initializes.
3. Explain the difference between `netif_carrier_off(dev)` and `netif_stop_queue(dev)`.

## Code-Based Questions
4. Write the `sk_buff` allocation and alignment sequence for an incoming Ethernet packet of `datalen` bytes, assuming non-NAPI reception.
5. Given a `struct sk_buff *skb`, write the calls to:
   - Check if there is at least 14 bytes of headroom.
   - Prepend a 14-byte Ethernet header.
   - Strip that 14-byte header on the receive side.

## Debugging Exercises
6. **Spot the Bug:**
```c
static irqreturn_t my_nic_irq(int irq, void *dev_id)
{
    struct net_device *dev = dev_id;
    struct my_priv *priv = netdev_priv(dev);
    /* TX complete */
    dev_kfree_skb(priv->tx_skb);
    return IRQ_HANDLED;
}
```
What is wrong with this interrupt handler?

7. **Spot the Bug:**
```c
void my_cleanup(void)
{
    free_netdev(my_dev);
    unregister_netdev(my_dev);
}
```
What will happen when this module is unloaded?

## Practical Linux Exercises
8. Run `ip -s link show` on your Linux machine and identify the MTU, MAC address, and RX/TX packet/drop counters for your primary interface.
9. Run `cat /proc/net/softnet_stat` and research what the columns represent (total packets processed, dropped, time_squeeze).

## Scenario-Based Questions
10. You are writing a driver for a 10 Gbps NIC. Under heavy traffic, `top` shows 100% `si` (software/hardware interrupt) CPU usage and packets are being dropped. Which kernel mechanism from this chapter should you implement, and what are its three main steps?

---

## Solutions and Explanations
1. **IP Toggling:** If `sn0` sent a packet to `sn1`'s local IP without modification, the Linux kernel's routing table would route it through `lo` (loopback) instead of `snull`. Toggling the 3rd octet's LSB makes the packet appear to come from a remote network.
2. **`ether_setup(dev)`:** Initializes Ethernet defaults: `mtu = 1500`, `hard_header_len = 14`, `addr_len = 6`, `type = ARPHRD_ETHER`, `tx_queue_len = 1000`, `flags = IFF_BROADCAST | IFF_MULTICAST`.
3. **`netif_carrier_off` vs `netif_stop_queue`:** `netif_carrier_off()` reports physical link loss (cable unplugged) to the kernel/userspace. `netif_stop_queue()` pauses the kernel from calling `hard_start_xmit()` (e.g., when the TX ring is full).
4. **RX `sk_buff` sequence:**
   ```c
   skb = dev_alloc_skb(datalen + 2);
   skb_reserve(skb, 2);
   memcpy(skb_put(skb, datalen), pkt_data, datalen);
   skb->dev = dev;
   skb->protocol = eth_type_trans(skb, dev);
   netif_rx(skb);
   ```
5. **`sk_buff` headroom/push/pull:**
   - Check: `if (skb_headroom(skb) >= 14)`
   - Prepend: `skb_push(skb, 14);`
   - Strip: `skb_pull(skb, 14);`
6. **Bug 1:** `dev_kfree_skb()` must not be called in hard IRQ context; use `dev_kfree_skb_irq(priv->tx_skb)` instead.
7. **Bug 2:** `free_netdev(my_dev)` frees `my_dev` *before* `unregister_netdev(my_dev)` uses it—causing a **use-after-free kernel panic**. Always call `unregister_netdev()` first, then `free_netdev()`.
8. **Practical:** `ip -s link show` displays `mtu 1500`, `link/ether xx:xx:xx:xx:xx:xx`, and `RX:` / `TX:` byte/packet/error/dropped counters.
9. **Practical:** `/proc/net/softnet_stat` shows per-CPU `NET_RX_SOFTIRQ` statistics: column 1 = processed packets, column 2 = dropped packets, column 3 = `time_squeeze` (NAPI budget/time exhausted).
10. **10 Gbps NIC:** Implement **NAPI**: (1) Disable RX interrupts in the hard IRQ and call `napi_schedule()` (`netif_rx_schedule()`); (2) Process packets in batches inside `poll()` using `netif_receive_skb()` up to `budget`; (3) Call `napi_complete_done()` (`netif_rx_complete()`) and re-enable RX interrupts when the ring is empty.
