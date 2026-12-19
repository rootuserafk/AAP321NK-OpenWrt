# OpenWrt Platform and Installation Notes

> **Important:** This repository does **not** provide installation instructions, firmware images, or bootloader modification procedures.

## Official Support Status

- The Airtel/Nokia AAP321NK does **not** have official upstream OpenWrt support.
- The device uses a vendor-signed boot chain (`U-Boot 2016.01` on Qualcomm IPQ5018), which means standard OpenWrt factory or sysupgrade flashing methods are not supported.

## Testing Scope

The observations in this repository were gathered on an experimental `aarch64_cortex-a53` OpenWrt environment (`SNAPSHOT r36511+3-19ff245b92`, kernel `6.18.52`) to evaluate real-world memory capacity, overlay storage, and multi-service stability on the hardware.

Anyone considering this device for OpenWrt should note that:
- There is no official OpenWrt wiki page, target profile, or supported recovery image.
- Hardware support (including dual-band `ath11k` Wi-Fi and QCA8337 Ethernet) and ~375 MB usable RAM impose significant constraints even when OpenWrt is running.
