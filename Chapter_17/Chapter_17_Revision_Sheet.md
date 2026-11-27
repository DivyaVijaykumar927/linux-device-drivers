# Chapter 17 Quick Revision Sheet — Network Drivers

## Key Definitions (one-liners)
- **`struct net_device`**: Kernel representation of a network interface (replaces `/dev` nodes).
- **`struct sk_buff`**: Socket buffer holding a single packet with $O(1)$ headroom/tailroom manipulation.
- **NAPI (New API)**: Hybrid interrupt + polling mechanism to prevent receive livelock under high load.
- **MTU**: Maximum Transmission Unit (1500 octets for standard Ethernet).
- **Octet**: 8-bit unit in networking terminology.

## Important APIs
| API | Purpose | Signature / Usage | Return Value |
|---|---|---|---|
| `alloc_netdev` | Allocate `net_device` | `alloc_netdev(sizeof_priv, name, setup)` | `struct net_device *` or `NULL` |
| `register_netdev` | Register interface | `register_netdev(struct net_device *dev)` | `0` on success, `< 0` on error |
| `unregister_netdev` | Unregister interface | `unregister_netdev(struct net_device *dev)` | `void` |
| `free_netdev` | Free `net_device` | `free_netdev(struct net_device *dev)` | `void` |
| `netif_start_queue` | Allow TX | `netif_start_queue(dev)` | `void` |
| `netif_stop_queue` | Pause TX | `netif_stop_queue(dev)` | `void` |
| `netif_wake_queue` | Resume TX | `netif_wake_queue(dev)` | `void` |
| `netif_rx` | Deliver RX (non-NAPI) | `netif_rx(struct sk_buff *skb)` | `NET_RX_SUCCESS` / `NET_RX_DROP` |
| `netif_receive_skb` | Deliver RX (NAPI) | `netif_receive_skb(struct sk_buff *skb)` | `NET_RX_SUCCESS` / `NET_RX_DROP` |
| `dev_alloc_skb` | Allocate `sk_buff` | `dev_alloc_skb(unsigned int length)` | `struct sk_buff *` or `NULL` |
| `skb_reserve` | Reserve headroom | `skb_reserve(skb, len)` | `void` |
| `skb_put` | Append data | `skb_put(skb, len)` | `unsigned char *` (old `tail`) |
| `skb_push` | Prepend header | `skb_push(skb, len)` | `unsigned char *` (new `data`) |
| `skb_pull` | Strip header | `skb_pull(skb, len)` | `unsigned char *` (new `data`) |

## Important Data Structures
- **`struct net_device`**: `name`, `mtu`, `hard_header_len`, `dev_addr`, `flags`, `features`, `trans_start`, `watchdog_timeo`, `netdev_ops`.
- **`struct sk_buff`**: `head`, `data`, `tail`, `end`, `len`, `dev`, `protocol`, `ip_summed`.
- **`struct net_device_stats`**: `rx_packets`, `tx_packets`, `rx_bytes`, `tx_bytes`, `rx_errors`, `tx_errors`, `rx_dropped`, `tx_dropped`.

## Important Commands/Tools
- `ip link set sn0 up` / `ifconfig sn0 up` — Triggers `dev->open()`
- `ip -s link show` — Displays `net_device_stats`
- `ethtool eth0` — Queries link/driver settings

## Important Workflows
1. **Driver Init**: `alloc_netdev()` → initialize fields/`netdev_ops` → `register_netdev()`.
2. **TX Path**: `hard_start_xmit(skb, dev)` → DMA/copy → `dev->trans_start = jiffies` → (on TX IRQ) `dev_kfree_skb_irq(skb)` + `netif_wake_queue(dev)`.
3. **RX Path (NAPI)**: RX IRQ → disable RX IRQ + `napi_schedule()` → `poll()` loops `netif_receive_skb()` up to `budget` → `napi_complete_done()` + re-enable RX IRQ.

## Critical Concepts
- Always `skb_reserve(skb, 2)` on Ethernet RX to align the IP header on a 16-byte boundary.
- Always call `unregister_netdev()` **before** `free_netdev()`.
- Use `dev_kfree_skb_irq()` inside interrupt handlers, never `dev_kfree_skb()`.

## Chapter at a Glance
```mermaid
flowchart LR
    A["alloc_netdev + register_netdev"] --> B["open(): netif_start_queue"]
    B --> C["TX: hard_start_xmit(skb)"]
    B --> D["RX: IRQ -> netif_rx / NAPI poll -> netif_receive_skb"]
    C --> E["TX IRQ: dev_kfree_skb_irq + netif_wake_queue"]
    B --> F["stop(): netif_stop_queue"]
```
