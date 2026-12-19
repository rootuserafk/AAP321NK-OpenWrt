# Hardware Overview

This document summarizes the confirmed hardware specifications and NAND flash layout of the Airtel/Nokia AAP321NK, verified against device tree dumps (`owrt_mem.dts`), `/proc/mtd` captures, and stock precheck logs.

## Confirmed Specifications

| Subsystem | Specification | Verification Source |
|---|---|---|
| **Model** | Airtel/Nokia AAP321NK | DTS `model = "Airtel/Nokia AAP321NK"`, stock precheck log |
| **SoC** | Qualcomm IPQ5018 | DTS `compatible = "airtel,aap321nk", "qcom,ipq5018"` |
| **CPU** | Dual-core ARM Cortex-A53 (`arm,cortex-a53`, `cpus: 0-1`) | DTS `cpus`, live state capture |
| **Architecture** | `aarch64` (mainline) / `ipq50xx_32` (stock 32-bit kernel) | Live state capture, stock provenance |
| **2.4 GHz Radio** | Integrated IPQ5018 Wi-Fi (`qcom,ipq5018-wifi` at `0xc000000`) | DTS `wifi@c000000`, `iwinfo` (`802.11ax/n/g/b`, `phy0-ap0`) |
| **5 GHz Radio** | Qualcomm QCN6122 (`qcom,qcn6122-wifi` at `0xb00a040` / `0xb00b040`) | DTS `wifi@b00a040`, `ath11k/QCN6122/hw1.0`, `iwinfo` (`802.11ax/ac/n`, `phy1-ap0`) |
| **Ethernet Switch** | Qualcomm Atheros QCA8337 (`qca,qca8337` at `ethernet-switch@17`) | DTS `mdio@90000` |
| **Ethernet Ports** | `wan`, `lan1`, `lan2` (bridged as `br-lan`) | UCI network configuration |
| **Bootloader** | U-Boot 2016.01 (RSA-signed `0:APPSBL` / `0:APPSBL_1`) | Bootloader analysis & provenance notes |
| **Stock Firmware** | `AAP321NK_R_3.0` (`1.2404.491`, OpenWrt 19.07-SNAPSHOT, Linux `5.4.213`) | Stock precheck log & provenance notes |

## Memory Map

In the mainline OpenWrt device tree (`owrt_mem.dts`), the `/memory@40000000` node declares:

- **Base / Size:** `0x44000000` / `0x1c000000` (448 MB addressable by Linux)
- **Reserved Memory Regions:**
  - `0x4a400000` (4 MB)
  - `0x4a800000` (2 MB)
  - `0x4aa00000` (1 MB)
  - `0x4ab00000` (1 MB, `qcom,smem`)
  - `0x4ac00000` (2 MB)
  - `0x4b000000` (48 MB)

After TrustZone/firmware reservations and kernel overhead, OpenWrt reports approximately **375 MB** of usable system RAM.

## NAND Flash Layout (`/proc/mtd`)

Captured from `/proc/mtd` on the live system (`erasesize = 0x00020000` / 128 KB):

| MTD | Size | Name | Role / Notes |
|---|---|---|---|
| `mtd0` | `0x00140000` (1.25 MB) | `0:SBL1` | Secondary Boot Loader (signed, verified by PBL) |
| `mtd1` | `0x00140000` (1.25 MB) | `0:MIBIB` | Partition table |
| `mtd2`, `mtd3` | `0x00100000` (1 MB each) | `0:BOOTCONFIG`, `0:BOOTCONFIG1` | A/B boot configuration |
| `mtd4`, `mtd5` | `0x00200000` (2 MB each) | `0:QSEE`, `0:QSEE_1` | TrustZone firmware (plaintext ELF on tested unit) |
| `mtd6`, `mtd7` | `0x00100000` (1 MB each) | `0:DEVCFG`, `0:DEVCFG_1` | Signed device configuration |
| `mtd8`, `mtd9` | `0x00100000` (1 MB each) | `0:CDT`, `0:CDT_1` | DDR configuration |
| `mtd10` | `0x00140000` (1.25 MB) | `0:APPSBLENV` | U-Boot environment |
| `mtd11` | `0x002c0000` (2.75 MB) | `RI` | Runtime info |
| `mtd12`, `mtd13` | `0x001c0000` (1.75 MB each) | `0:APPSBL`, `0:APPSBL_1` | Signed U-Boot A/B |
| `mtd14` | `0x00140000` (1.25 MB) | `0:ART` | Wi-Fi radio calibration (must remain untouched) |
| `mtd15`, `mtd16` | `0x02000000` (32 MB each) | `cfg`, `cfg_1` | UBI config volumes (vendor `/configs`) |
| `mtd17` | `0x00080000` (512 KB) | `0:TRAINING` | DDR training |
| `mtd18` | `0x06400000` (100 MB) | `rootfs` | Slot A UBI (signed stock firmware) |
| `mtd19` | `0x06400000` (100 MB) | `rootfs_1` | Slot B UBI (used for OpenWrt `kernel`, `rootfs`, `rootfs_data`) |
| `mtd20` | `0x02000000` (32 MB) | `log` | Vendor logs / pstore |
| `mtd21` | `0x00c00000` (12 MB) | `extfs` | Spare partition |
| `mtd22` | `0x0aac0000` (171 MB) | `user_data` | UBI mounted at `/opt` on stock |

## Official OpenWrt Support Status

As of this writing, the Airtel/Nokia AAP321NK does **not** have official upstream OpenWrt support. The vendor bootloader enforces image signature verification, so standard OpenWrt factory or sysupgrade flashing is not supported.
