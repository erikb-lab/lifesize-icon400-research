# Lifesize Icon 400 — NAND Flash Research

## Hardware
- **SoC**: TI DM8168 "Netra" (ARM Cortex-A8 ~1GHz, SGX530 GPU)
- **RAM**: 512MB
- **Flash**: NAND, ~1.5GB total
- **Kernel**: Linux 2.6.37
- **Bootloader**: U-Boot 2010.06
- **Firmware**: LS_RM3_4.5.7

## NAND Partition Layout

| MTD | Name | Raw Size | Offset |
|-----|------|----------|--------|
| mtd0 | u-boot | 384 KB | 0x00000000 |
| mtd1 | u-boot_env_bak | 64 KB | 0x00060000 |
| mtd2 | u-boot_env | 64 KB | 0x00070000 |
| mtd3 | scratch | 4 MB | 0x00080000 |
| mtd4 | boot1 (kernel) | 20 MB | 0x00480000 |
| mtd5 | root1 (active rootfs, yaffs2) | 458 MB | 0x01880000 |
| mtd6 | boot2 (kernel backup) | 20 MB | 0x1C280000 |
| mtd7 | root2 (backup rootfs, yaffs2) | 458 MB | 0x1D680000 |
| mtd8 | data (r/w, yaffs2) | 64 MB | 0x3C080000 |

**Total raw**: ~1.024 GB  
**Active rootfs**: mtd5/root1 — 458MB, 424MB used (93%)  
**Data partition**: mtd8 — 64MB, 25MB used, mounted at `/data`

## Full Flash Dump

See [Releases](../../releases) for `full_flash.gz` — all 9 partitions concatenated, gzip compressed.

To extract individual partitions, decompress first then use offsets above with `dd`.

## Key Binaries (in root1)
- `/usr/local/lifesize/daemons/` — all application daemons
- `/usr/local/lifesize/drivers/parks_fpga.ko` — camera FPGA SPI driver
- `/lib/modules/2.6.37/extra/` — all out-of-tree kernel modules
- `/usr/bin/gst-launch-0.10` — GStreamer 0.10

## Notable Kernel Modules
| Module | Major | Purpose |
|--------|-------|---------|
| lsrtp | 247 | Kernel-level RTP sender |
| lsvpss | 244 | Video Processing SubSystem |
| usenc | 248 | User-space encoder interface |
| parks_fpga | 252 | Camera FPGA (SPI-connected, GPIO class) |
| pvrsrvkm | 240 | PowerVR SGX530 GPU |

## Video Pipeline
```
Camera sensor → FPGA (parks_fpga/SPI) → VPSS (lsvpss) → VRM → VICP encoder (vencManager) → lsrtp → RTP/UDP
```

## Findings
- H.264 hardware encoder confirmed working via SIP self-call
- Pre-binding RTP port 50000 AND RTCP port 50001 before INVITE is required (prevents ICMP port-unreachable teardown)
- lsrtp sends via loopback (lo), not eth0
- CAM_FPGA_* devices are control-only (SPI register writes), not video data devices
- VISCA PTZ via `/dev/ttyS2`, daemon `vdirect_camera`
- Ruby 1.8.7 on-device with WEBrick and Switchboard bindings (sblib)
