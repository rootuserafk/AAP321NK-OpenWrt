# Stability Observations

## Summary

Based on my testing of OpenWrt (`SNAPSHOT r36511+3-19ff245b92`, kernel `6.18.52`) on the Airtel/Nokia AAP321NK, **OpenWrt has not been sufficiently stable to recommend this device as a dependable multi-service router.**

## Observed Failure Modes

### 1. Out-of-Memory (OOM) Process Termination

Under multi-service load (base routing + Wi-Fi + AdGuard Home + Tailscale/monitoring), memory usage reached ~295–297 MB (~81% of the ~375 MB usable RAM), leaving ~77.6 MB free. Subsequent memory spikes triggered kernel OOM kills, terminating background processes automatically.

- **AdGuard Home** experienced repeated OOM-related termination.
- **DNS resolution** was disrupted whenever AdGuard Home was killed while acting as the primary LAN DNS resolver.

### 2. Mitigation Attempts and Persistent Pressure

To reduce system load and improve stability, the following changes were tested:
- Disabled the 2.4 GHz radio, leaving only a single 5 GHz (`VHT80`) wireless interface active
- Uninstalled Tailscale
- Switched primary connectivity to Ethernet

Even with these reductions, `available` RAM dropped to `19,764 kB` (~19.3 MiB) out of `374,956 kB`, and `AdGuardHome` (~60 MB `anon-rss`) was still repeatedly terminated by the OOM killer.

### 3. Recovery Overhead

Because this device lacks official OpenWrt support and uses a vendor-signed boot chain, recovering from a kernel hang or service failure is less straightforward than on natively supported OpenWrt routers.

## Scope and Caveats

- These stability issues were observed under a **multi-service** workload.
- A minimal OpenWrt configuration (routing + Wi-Fi only, without AdGuard Home, Tailscale, or heavy telemetry) was not the source of the repeated OOM kills, though the ~375 MB RAM ceiling remains a structural constraint.
- Different OpenWrt snapshots, kernel versions, or memory-tuning setups (e.g., `zram-swap`, reduced `gc` targets) may behave differently.
