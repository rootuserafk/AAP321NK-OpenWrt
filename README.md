# AAP321NK-OpenWrt

Real-world OpenWrt testing, hardware observations, stability notes, and resource limitations of the Airtel/Nokia AAP321NK (Qualcomm IPQ5018).

> **Disclaimer:** This is an independent community research repository and is not affiliated with, endorsed by, or supported by Airtel, Nokia, or Qualcomm. **This repository is not an installation guide** and does **not** explain how to flash, unlock, modify, or bypass ISP-supplied or carrier-locked devices. It strictly documents observed hardware specifications, memory constraints, and OpenWrt stability findings.

## 1. Project Introduction

This repository documents real-world testing and resource observations when running OpenWrt on the Airtel/Nokia AAP321NK (Qualcomm IPQ5018). Rather than serving as an installation or modification guide, these notes focus on hardware constraints, memory headroom, and stability under multi-service workloads.

All observations reflect testing on a single unit and specific software builds. They are shared to help developers evaluate the platform's practical limits before investing time in it.

## 2. Device and Hardware Identification

Observed hardware specifications for the Airtel/Nokia AAP321NK:

| Component | Identification |
|---|---|
| Device | Airtel/Nokia AAP321NK |
| SoC | Qualcomm IPQ5018 (dual-core ARM Cortex-A53) |
| Platform | Qualcomm IPQ5018 (`aarch64_cortex-a53`) |
| Wi-Fi (2.4 GHz) | IPQ5018 integrated Wi-Fi |
| Wi-Fi (5 GHz) | Qualcomm QCN6122 |
| Ethernet Switch | Qualcomm Atheros QCA8337 |
| Bootloader | U-Boot 2016.01 |
| Stock Firmware | `AAP321NK_R_3.0` |

See [docs/hardware-overview.md](docs/hardware-overview.md) for general hardware notes.

## 3. Testing Environment

Testing was conducted on an OpenWrt snapshot environment:

- **OpenWrt Build:** `OpenWrt SNAPSHOT r36511+3-19ff245b92` (`qualcommax/ipq50xx`)
- **Kernel:** `6.18.52 #0 SMP` (`aarch64 GNU/Linux`)
- **Target Architecture:** `aarch64_cortex-a53`
- **Reported Usable RAM:** `374,956 kB` (`366.17 MiB` in LuCI, ~375 MB), `Swap: 0`
- **Overlay Storage:** `69.9 MB` (`/dev/ubi0_2` mounted on `/overlay`, `19.2M` used / `47.1M` available)

![LuCI System Overview](docs/images/luci-system-info.png)

## 4. Experience with OpenWrt

While OpenWrt can run on the AAP321NK for basic routing and wireless functions, **OpenWrt has not been sufficiently stable in my testing to recommend this device as a dependable multi-service router.**

See [docs/openwrt-installation.md](docs/openwrt-installation.md) and [docs/stability-observations.md](docs/stability-observations.md).

## 5. Resource and Memory Limitations

Available system resources become a significant limitation when running additional services alongside base routing and Wi-Fi:

- **Observed memory consumption:** reached approximately 295–297 MB in baseline testing, and up to `335.36 MiB / 366.17 MiB (91%)` in LuCI under load
- **Observed available memory:** approximately 77.6 MB in earlier testing, dropping to `21.54 MiB (5%)` in LuCI (`19,764 kB` in `free`)
- **Peak observed memory usage:** approximately 81% in earlier observation, and 91% in LuCI

![LuCI Memory Usage](docs/images/luci-memory-usage.png)

Under memory pressure, the Linux kernel triggered automatic process termination and Out-Of-Memory (OOM) related failures. See [docs/resource-limitations.md](docs/resource-limitations.md) and [findings/memory-usage.md](findings/memory-usage.md).

## 6. Background Service Problems

I experienced recurring problems running background services alongside normal router functionality, particularly:

- **AdGuard Home:** experienced repeated OOM-related termination during testing, even after disabling 2.4 GHz Wi-Fi, uninstalling Tailscale, and switching to Ethernet for stability ([findings/adguard-home.md](findings/adguard-home.md)).
- **Tailscale:** experienced operational problems during testing and was uninstalled to free system resources ([findings/tailscale.md](findings/tailscale.md)).
- **Other background applications:** additional services competed for the remaining memory headroom.

See [docs/background-services.md](docs/background-services.md) for details.

## 7. Overall Conclusion

Although OpenWrt can run on the Airtel/Nokia AAP321NK, my experience suggests that the available resources and observed stability issues make it a poor choice for a reliable multi-service router. Anyone considering this device should evaluate its limitations before investing time in the project.

## 8. Limitations of These Findings

- These observations come from a single unit running a specific snapshot (`r36511+3-19ff245b92`, kernel `6.18.52`).
- Individual memory and OOM observations are not guaranteed benchmarks; different package selections, swap/zram configurations, or leaner builds may behave differently.
- Official upstream OpenWrt support does not exist for this device, and no claim is made that every build or configuration will exhibit identical behavior.

## 9. Contributing

Independent test reports, memory profiles, and hardware corrections from other developers are welcome. Please review [CONTRIBUTING.md](CONTRIBUTING.md) and use [templates/test-report.md](templates/test-report.md) when submitting new observations.

## Repository Map

- [docs/hardware-overview.md](docs/hardware-overview.md) — Hardware summary and support status
- [docs/openwrt-installation.md](docs/openwrt-installation.md) — Platform and boot-compatibility notes
- [docs/reverse-engineering.md](docs/reverse-engineering.md) — High-level platform architecture notes
- [docs/resource-limitations.md](docs/resource-limitations.md) — RAM and overlay storage constraints
- [docs/stability-observations.md](docs/stability-observations.md) — Stability and OOM behavior under load
- [docs/background-services.md](docs/background-services.md) — Multi-service contention analysis
- [findings/memory-usage.md](findings/memory-usage.md) — Individual memory observations
- [findings/adguard-home.md](findings/adguard-home.md) — AdGuard Home OOM notes
- [findings/tailscale.md](findings/tailscale.md) — Tailscale operational notes
- [LICENSE-STATUS.md](LICENSE-STATUS.md) — Licensing and third-party status
- [SECURITY.md](SECURITY.md) — Sanitization and responsible disclosure policy
