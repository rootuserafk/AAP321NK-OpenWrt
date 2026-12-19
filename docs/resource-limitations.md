# Resource Limitations

This document details the memory and storage constraints observed on the Airtel/Nokia AAP321NK under OpenWrt (`SNAPSHOT r36511+3-19ff245b92`, kernel `6.18.52`).

## 1. RAM Budget (~375 MB Usable)

Although the IPQ5018 platform and device tree allocate `0x1c000000` (448 MB) starting at `0x44000000`, several regions are carved out before Linux userspace sees available memory:

- **Reserved memory in DTS:** 58 MB total across SMEM, TrustZone/QSEE, and subsystem buffers (`0x4a400000`–`0x4e000000` range).
- **Kernel + `coherent_pool=2M` + `swiotlb=1` + page tables:** further reduce free memory.
- **Reported usable RAM in OpenWrt:** approximately **375 MB**.

### Observed Memory Consumption

During testing with routing, dual-band Wi-Fi (`ath11k` for IPQ5018 + QCN6122), LuCI, and background services active:

| Metric | Observed Value |
|---|---|
| Reported Total RAM | ~375 MB |
| Observed Memory Consumption | ~295–297 MB |
| Observed Available Memory | ~77.6 MB |
| Peak Observed Utilization | ~81% |

*Note: These are point-in-time observations from a single unit, not controlled benchmarks.*

## 2. Why ~77.6 MB Headroom Is Critical

On an `aarch64` router running `ath11k` Wi-Fi firmware and `nftables`/`firewall4`, ~77.6 MB of remaining memory leaves very little margin for:

- **Go-based daemons** (such as AdGuard Home and Tailscale), which allocate virtual memory aggressively and spike during blocklist reloads, garbage collection, or TLS/DERP handshakes.
- **Kernel page cache and skb/conntrack allocations** during bursts of LAN/WAN traffic.
- **Package upgrades or LuCI operations** (`apk`, `rpcd`, `uhttpd`).

When memory spikes exceed the ~77.6 MB buffer (without swap), the Linux OOM killer intervenes immediately.

## 3. Overlay Storage (~69.9 MB)

NAND slot B (`mtd19` / `rootfs_1`) is 100 MB total and must hold:

1. `kernel` volume (~13.8 MB)
2. `rootfs` squashfs volume
3. `rootfs_data` UBIFS persistent overlay (~69.9 MB observed)

While ~69.9 MB is sufficient for core OpenWrt packages and LuCI, installing large binaries (e.g., AdGuard Home, Tailscale, GeoIP databases, query logs, or packet capture histories) rapidly consumes overlay space unless logs and caches are redirected to `/tmp` (which further reduces available RAM!).

This creates a direct **RAM-vs-flash dilemma**:
- Keeping logs/caches in `/tmp` exhausts the ~375 MB RAM and triggers OOM kills.
- Keeping logs/caches on UBIFS overlay (`rootfs_data`) risks exhausting the ~69.9 MB overlay and wearing NAND flash.
