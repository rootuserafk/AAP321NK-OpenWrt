# Platform Architecture Notes

This document summarizes general, non-proprietary architectural characteristics of the Airtel/Nokia AAP321NK hardware platform relevant to OpenWrt evaluation.

> **Note:** No vendor firmware, proprietary binaries, memory offsets, or boot-bypass procedures are documented or distributed in this repository.

## Hardware Platform Summary

- **SoC:** Qualcomm IPQ5018 (dual-core ARM Cortex-A53)
- **Bootloader:** U-Boot 2016.01 with vendor-signed boot verification
- **Wireless:** IPQ5018 integrated 2.4 GHz radio + Qualcomm QCN6122 5 GHz radio
- **Ethernet:** Qualcomm Atheros QCA8337 switch

## Implications for OpenWrt

1. **Signed Boot Chain:** Because the vendor bootloader enforces image signature verification, standard OpenWrt flashing is not available to end users.
2. **Memory Reservations:** On IPQ5018 platforms, subsystem and firmware memory reservations reduce the total RAM visible to Linux, resulting in approximately **375 MB** of usable system memory in OpenWrt testing.
3. **Flash Partitioning:** Persistent overlay space in the tested environment was approximately **69.9 MB**, which constrains the number of user-space packages and logs that can be stored locally.
