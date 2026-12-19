# Finding: Tailscale Behavior

## Environment

- **Device:** Airtel/Nokia AAP321NK (Qualcomm IPQ5018)
- **OpenWrt:** `SNAPSHOT r36511+3-19ff245b92`
- **Kernel:** `6.18.52` (`aarch64_cortex-a53`)
- **Reported Total RAM:** ~375 MB

## Observed Behavior

- Tailscale experienced **operational problems** during testing on the AAP321NK alongside normal router functionality and other background services.
- Under the ~375 MB RAM ceiling, running Tailscale alongside AdGuard Home and Wi-Fi contributed to memory pressure and overall instability.
- Tailscale was subsequently **uninstalled** from the unit to free memory and stabilize basic routing/Ethernet connectivity.

## Notes

- Tailscale is a Go binary whose resident memory footprint competes directly with other user-space services and `ath11k` buffers.
- No claim is made that Tailscale cannot run in isolation on a stripped-down build; this finding applies specifically to running it alongside normal router duties and additional background services on this device.
