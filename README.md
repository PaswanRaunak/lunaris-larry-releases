# Lunaris AOSP for OnePlus Nord CE 3 Lite 5G / Nord N30 5G (larry)

Unofficial Lunaris AOSP builds for larry (SM6375, Snapdragon 695), maintained by **Raunak Paswan**.

Current release: **v6** — Lunaris 3.14 (December 2026 cycle), Android 17 QPR2, security patch 2026-12-01, GMS variant, signed with release keys.

Downloads: [Releases](../../releases)

## Downloads and verification

Every file has a SHA-256 checksum in `SHA256SUMS-v6.txt` in the release. Verify before flashing.

Windows (PowerShell):

```
Get-FileHash <file> -Algorithm SHA256
```

Linux / macOS:

```
sha256sum -c SHA256SUMS-v6.txt
```

The ROM zip is split into `.001` and `.002` parts because GitHub caps single files at 2 GB. Rejoin before flashing:

Windows (cmd): `copy /b Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed-v6.zip.001+Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed-v6.zip.002 Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed-v6.zip`

Linux / macOS: `cat Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed-v6.zip.001 Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed-v6.zip.002 > Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed-v6.zip`

Rejoined SHA-256: `5c1068d9f91ba087b68f7fd69dfd174a699e7e4e20f3e73fa9508c737fdd502e`

The full fastboot image set zip (`Lunaris-larry-signed-img-v6.zip`, 3.1 GB) is not on GitHub for the same size reason. The four images needed for first-time install (boot, vendor_boot, dtbo, vbmeta) are attached directly to the release and are extracted from that same signed set.

## First-time install (wipes data)

Requires an unlocked bootloader. Unlocking wipes the phone.

1. Settings > About > tap Build number 7x, enable OEM unlocking. Reboot to bootloader.
2. `fastboot flashing unlock` and confirm on the device (wipes data).
3. Flash the images from the release:

```
fastboot flash boot boot.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash dtbo dtbo.img
fastboot flash vbmeta vbmeta.img
```

4. `fastboot reboot recovery` > Apply update > Apply from ADB, then `adb sideload <rom zip>`.
5. Format data, reboot. First boot takes 5 to 10 minutes.

## Updating from v3, v4 or v5 (no wipe)

Same signing keys, so it installs as a local update. Boot to recovery > Apply update > Apply from ADB > `adb sideload <rom zip>`. No wipe needed.

## Known issues

- VINTF kernel-config check is bypassed at build time: the 5.4 kernel does not ship `CONFIG_AS_IS_LLVM` and `CONFIG_NET_SCH_TBF` required by framework compatibility matrix level 7. Same kernel configuration as v4 and v5, no functional impact observed.
- This is an unofficial build. Back up before flashing; you flash at your own risk.

## Included device-specific work (v6)

- ViPER4AndroidFX audio engine with 32 and 64-bit driver libs, wired into device audio effects
- Lunaris Dolby audio (Dolby libraries and dap effect entries)
- Volume stuck-at-full fix (root cause: `volume_listener` audio effect, removed)
- 120 Hz SurfaceFlinger animation config, ADPF, powerhal sepolicy fixes; SettingsProvider seeds 120 Hz peak refresh rate on fresh profiles
- Real About-page card values (marketname, SoC) and easter egg disabled
- GameBar included

Full changelog: `CHANGELOG-v6.md` in the release.

## Source

- Device trees, vendor, kernel, hardware: [Larry-ROM-Archive](https://github.com/orgs/Larry-ROM-Archive/repositories)
- ROM base: [Lunaris-AOSP](https://github.com/Lunaris-AOSP)

## Disclaimer

Unofficial software, no warranty. You are responsible for anything that happens to your device. Do not re-share these zips with the signing keys stripped or re-signed builds without saying so; v3 to v6 update cleanly because the keys did not change.
