# Lunaris AOSP for OnePlus Nord CE 3 Lite 5G / Nord N30 5G (larry)

Unofficial Lunaris AOSP builds for larry (SM6375, Snapdragon 695), maintained by **Raunak Paswan**.

Current release: **Lunaris 3.15** (December 2026 cycle) — SDK 36, security patch 2026-12-01, GMS variant, signed with release keys.

This GitHub repo hosts documentation, changelogs and checksums only. ROM and fastboot image downloads are hosted on SourceForge: [sourceforge.net/projects/lunaris-larry](https://sourceforge.net/projects/lunaris-larry)

## Downloads

SourceForge folder: [Lunaris 3.15](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.15/)

| File | Download | Purpose |
|---|---|---|
| `Lunaris-AOSP-larry-Unofficial-3.15-GMS-signed.zip` | [Download](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.15/Lunaris-AOSP-larry-Unofficial-3.15-GMS-signed.zip/download) | ROM ZIP for local update or recovery sideload. |
| `boot.img` | [Download](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.15/boot.img/download) | Fastboot image (first-time install only). |
| `vendor_boot.img` | [Download](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.15/vendor_boot.img/download) | Fastboot image (first-time install only). |
| `dtbo.img` | [Download](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.15/dtbo.img/download) | Fastboot image (first-time install only). |
| `vbmeta.img` | [Download](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.15/vbmeta.img/download) | Fastboot image (first-time install only). |
| `SHA256SUMS.txt` | [Download](https://github.com/PaswanRaunak/lunaris-larry-releases/releases/download/3.15/SHA256SUMS.txt) | SHA-256 checksums for the files above. |

Checksums and the full changelog are also attached to the [GitHub release](https://github.com/PaswanRaunak/lunaris-larry-releases/releases/tag/3.15).

## Verify before flashing

Windows (PowerShell):

```
Get-FileHash <file> -Algorithm SHA256
```

On macOS, run `shasum -a 256 -c SHA256SUMS.txt`. On Linux, run

```
sha256sum -c SHA256SUMS.txt
```

ROM zip SHA-256: `9540ee692ac9f148dbee66bf3454ecb546a66b3fd68eb1efd51dd1fd0eb817ee`

## Updating from 3.14

Back up your data. On the previous build signed by this maintainer, select **Local update** in the updater and choose `Lunaris-AOSP-larry-Unofficial-3.15-GMS-signed.zip`. Reboot when prompted. You do not need to flash the four images or format data for this update.

Alternatively, boot to recovery, choose **Apply update → Apply from ADB** and run the sideload command below. Skip the first-time installation steps.

```sh
adb sideload Lunaris-AOSP-larry-Unofficial-3.15-GMS-signed.zip
```

## First-time install (wipes data)

Requires an unlocked bootloader. Unlocking wipes the phone.

1. Settings > About > tap Build number 7x, enable OEM unlocking. Reboot to bootloader.
2. `fastboot flashing unlock` and confirm on the device (wipes data).
3. Flash the four fastboot images:

```
fastboot flash boot boot.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash dtbo dtbo.img
fastboot flash vbmeta vbmeta.img
```

4. `fastboot reboot recovery` > Apply update > Apply from ADB, then `adb sideload Lunaris-AOSP-larry-Unofficial-3.15-GMS-signed.zip`.
5. Format data, reboot. First boot takes 5 to 10 minutes.

## What's new in Lunaris 3.15

- The redesigned Lunaris Bar adds a Morph expansion effect and events for weather, steps and recent activity.
- The lock screen gains a Music Clock, new notification layouts and more control over widget backgrounds. This update also fixes missing widget updates and a display issue after a quick fingerprint unlock.
- Screen recording now supports pause, resume and live annotations. The game panel adds per-game Vulkan driver selection.
- The launcher adds freeform layouts, more flexible widget resizing and separate icon settings for the home screen and app drawer.
- Quick Settings gets a redesigned expanded media player and animated tile resizing. Dialogs, toasts and the power menu have separate blur controls.
- Other upstream changes include Link Cleaner, File Dock, Multi Audio and fixes for app cloning and charging wake behavior.

See the [upstream changelog](https://github.com/Lunaris-AOSP/changelogs) for the full December 25 update. Feature availability varies by device.

## Device configuration

- ViPER4AndroidFX with 32-bit and 64-bit drivers, plus Lunaris Dolby audio
- Retained the volume fix that removes the `volume_listener` effect
- 120 Hz peak refresh rate on fresh profiles, with the existing SurfaceFlinger and ADPF settings
- GameBar, corrected device information in About phone and the original Play Store signature
- Same release signing identity as 3.14

## Known compatibility exception

The kernel lacks `CONFIG_AS_IS_LLVM` and `CONFIG_NET_SCH_TBF`. As in 3.14, packaging proceeded after checking that these were the only VINTF errors reported.

## Source

- Larry device tree, vendor, kernel and GameBar: [Larry-ROM-Archive](https://github.com/orgs/Larry-ROM-Archive/repositories)
- Shared SM6375 tree, vendor, OPlus hardware, Dolby and ViPER4AndroidFX: [oscaro-resources](https://github.com/oscaro-resources)
- ROM base: [Lunaris-AOSP](https://github.com/Lunaris-AOSP)

## Disclaimer

Unofficial build, provided without warranty. Back up your data before flashing. You are responsible for your own device.
