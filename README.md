# Lunaris AOSP for OnePlus Nord CE 3 Lite 5G / Nord N30 5G (larry)

Unofficial Lunaris AOSP builds for larry (SM6375, Snapdragon 695), maintained by **Raunak Paswan**.

Current release: **Lunaris 3.14** (December 2026 cycle) — Android 17 QPR2, security patch 2026-12-01, GMS variant, signed with release keys.

This GitHub repo hosts documentation, changelogs and checksums only. ROM and fastboot image downloads are hosted on SourceForge: [sourceforge.net/projects/lunaris-larry](https://sourceforge.net/projects/lunaris-larry)

## Downloads

SourceForge folder: [Lunaris 3.14](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.14/)

| File | Download | Purpose |
|---|---|---|
| `Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed.zip` | [Download](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.14/Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed.zip/download) | ROM zip. Sideload from recovery. |
| `boot.img` | [Download](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.14/boot.img/download) | Fastboot image (first-time install only). |
| `vendor_boot.img` | [Download](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.14/vendor_boot.img/download) | Fastboot image (first-time install only). |
| `dtbo.img` | [Download](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.14/dtbo.img/download) | Fastboot image (first-time install only). |
| `vbmeta.img` | [Download](https://sourceforge.net/projects/lunaris-larry/files/Lunaris%203.14/vbmeta.img/download) | Fastboot image (first-time install only). |
| `SHA256SUMS.txt` | [Download](https://github.com/PaswanRaunak/lunaris-larry-releases/releases/download/3.14/SHA256SUMS.txt) | SHA-256 checksums for the files above. |

Checksums and the full changelog are also attached to the [GitHub release](../../releases/tag/3.14).

## Verify before flashing

Windows (PowerShell):

```
Get-FileHash <file> -Algorithm SHA256
```

Linux / macOS:

```
sha256sum -c SHA256SUMS.txt
```

ROM zip SHA-256: `5c1068d9f91ba087b68f7fd69dfd174a699e7e4e20f3e73fa9508c737fdd502e`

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

4. `fastboot reboot recovery` > Apply update > Apply from ADB, then `adb sideload Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed.zip`.
5. Format data, reboot. First boot takes 5 to 10 minutes.

## Updating from an earlier signed build (no wipe)

If you are already running a build signed with the same release keys, boot to recovery > Apply update > Apply from ADB > `adb sideload Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed.zip`. No wipe needed.

## Device-specific changes

- ViPER4AndroidFX audio engine (32-bit and 64-bit driver libs) wired into device audio effects
- Lunaris Dolby audio (Dolby libraries and dap effect entries)
- Fixed volume stuck-at-full bug (removed `volume_listener` audio effect)
- 120 Hz SurfaceFlinger animation config, ADPF, powerhal sepolicy fixes, and 120 Hz peak refresh rate seeded on fresh profiles
- Accurate About phone device info (OnePlus Nord CE 3 Lite 5G, Snapdragon 695 5G)
- GameBar included

## Source

- Device trees, vendor, kernel, hardware: [Larry-ROM-Archive](https://github.com/orgs/Larry-ROM-Archive/repositories)
- ROM base: [Lunaris-AOSP](https://github.com/Lunaris-AOSP)

## Disclaimer

Unofficial build, provided without warranty. Back up your data before flashing; you are responsible for your own device.
