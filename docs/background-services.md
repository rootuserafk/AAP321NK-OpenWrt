# Background Services Analysis

During testing on OpenWrt `SNAPSHOT r36511+3-19ff245b92` (kernel `6.18.52`), several background services were evaluated alongside standard router duties.

## Services Evaluated

| Service | Role | Observed Behavior |
|---|---|---|
| `dnsmasq` | DHCP and DNS forwarding | Stable on its own for basic LAN duties |
| `adguardhome` | DNS filtering and adblocking | Repeated OOM-related termination under ~375 MB RAM |
| `tailscale` | Mesh VPN / remote access | Operational problems during testing under resource pressure |
| `uhttpd` / `luci` | Web administration UI | Functional, adds memory overhead during active sessions |

## Why Multi-Service Workloads Struggle

1. **Limited Headroom:** With ~295–297 MB consumed out of ~375 MB usable RAM (~81% utilization), only ~77.6 MB remained available.
2. **No Swap Space:** Without swap or zram configured, transient RSS spikes above the remaining ~77.6 MB trigger immediate Linux OOM killer intervention.
3. **Go Runtime Overhead:** Both AdGuard Home and Tailscale are Go-based services whose memory usage can spike during filter reloads, garbage collection cycles, or network state changes.
4. **Cascading DNS Impact:** When AdGuard Home is terminated by the OOM killer while handling LAN DNS, name resolution for connected clients is disrupted until the service recovers.

See individual service notes:
- [findings/adguard-home.md](../findings/adguard-home.md)
- [findings/tailscale.md](../findings/tailscale.md)
- [findings/memory-usage.md](../findings/memory-usage.md)
