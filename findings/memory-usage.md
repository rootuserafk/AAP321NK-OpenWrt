# Finding: Memory Usage Observations

## Environment

- **Device:** Airtel/Nokia AAP321NK (Qualcomm IPQ5018)
- **OpenWrt:** `SNAPSHOT r36511+3-19ff245b92`
- **Kernel:** `6.18.52` (`aarch64_cortex-a53`)
- **Reported Total RAM:** ~375 MB
- **Overlay Storage:** ~69.9 MB (`rootfs_data` on `mtd19`)

## Observed Figures

### Observation 1 (Multi-service baseline)
- **Observed memory consumption:** ~295–297 MB
- **Observed available memory:** ~77.6 MB
- **Observed peak utilization:** ~81% (in one observation)

### Observation 2 (2.4 GHz disabled, 5 GHz VHT80 only, Tailscale uninstalled, Ethernet active)

Captured from `free` and `df -h /overlay` at 2 days, 2 hours uptime (`load average: 0.10, 0.11, 0.09`):

```text
              total        used        free      shared  buff/cache   available
Mem:         374956      299876       26556       12960       48524       19764
Swap:             0           0           0
```

- **Overlay (`/dev/ubi0_2`):** `69.9M` total, `19.2M` used (`29%`), `47.1M` available.
- **LuCI Memory Snapshot:** `335.36 MiB / 366.17 MiB (91%)` used, `35.69 MiB (9%)` cached, and only `21.54 MiB (5%)` available.
- **Note:** Even with 2.4 GHz Wi-Fi disabled and Tailscale removed, `used` remained high and `available` dropped to `19.3 MiB`–`21.5 MiB`, leaving minimal headroom before OOM intervention.

![LuCI Memory Usage](../docs/images/luci-memory-usage.png)

*Disclaimer: These are individual point-in-time observations from a single unit, not controlled or repeatable benchmarks.*

## Analysis

With ~375 MB of usable RAM, baseline OS + dual-band `ath11k` firmware + firewall + LuCI already leaves limited headroom. Once memory usage reaches ~295–297 MB (~81%), only ~77.6 MB remains for:

- Kernel network buffers and connection tracking (`nf_conntrack`)
- Page cache / `/tmp` tmpfs files (including DNS logs or session files)
- Runtime memory spikes from Go-based user-space daemons

When transient allocations exceed the remaining ~77.6 MB, the kernel OOM killer terminates processes automatically.
