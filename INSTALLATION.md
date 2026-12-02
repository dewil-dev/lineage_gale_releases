# LineageOS 24 — Installation Guide

## Requirements

- Redmi 13C / POCO C65 (gale / gust)
- Unlocked bootloader
- ADB and Fastboot
- ROM ZIP, boot.img and dtbo.img from the same release
- Backup of all important data

## Clean installation

WARNING: Formatting data will erase your personal files.

1. Reboot into Fastboot:

   adb reboot bootloader

2. Flash the recovery boot image and DTBO:

   fastboot flash boot boot.img
   fastboot flash dtbo dtbo.img

3. Reboot into recovery:

   fastboot reboot recovery

4. Select Factory Reset > Format Data.
5. Select Apply Update > Apply from ADB.
6. Sideload the ROM:

   adb sideload lineage-24.0-20261202-UNOFFICIAL-gale.zip

7. Reboot system.

## Optional GApps

This is a Vanilla build. If you need GApps, reboot into recovery
after installing the ROM and sideload compatible Android 17 ARM64
GApps before the first system boot.

## Notes

- Do not relock the bootloader.
- Root is not included.
- Kernel: Mayuri 4.19.325.
- This is an unofficial beta build.
- Device testing is pending.
- GApps and root compatibility are not yet verified on this build.
