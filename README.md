# Lunaris AOSP for OnePlus Nord CE 3 Lite 5G / Nord N30 5G (larry)

Unofficial Lunaris AOSP builds for larry (SM6375, Snapdragon 695), maintained by **Raunak Paswan**.

Current release: **v6** — Lunaris 3.14 (December 2026 cycle), Android 17 QPR2, security patch 2026-12-01, GMS variant, signed with release keys.

This GitHub repo hosts documentation, changelogs and checksums only. All downloads are on SourceForge: [sourceforge.net/projects/lunaris-larry](https://sourceforge.net/projects/lunaris-larry)

## Downloads

Release page on SourceForge: [files/v6](https://sourceforge.net/projects/lunaris-larry/files/v6/)

| File | Purpose |
|---|---|
| `Lunaris-AOSP-larry-Unofficial-3.14-GMS-signed-v6.zip` | The ROM. Sideload from recovery. Single file, 2.6 GB. |
| `boot.img`, `vendor_boot.img`, `dtbo.img`, `vbmeta.img` | Fastboot images, needed for first-time install only. |
| `SHA256SUMS-v6.txt` | SHA-256 checksums for everything above. |
| `VERIFY-v6.txt`, `CHANGELOG-v6.txt` | Pre-release verification results and full changelog. |

The checksums, changelog and verify file are also attached to the [GitHub release notes](../../releases/tag/v6).

## Verify before flashing

Windows (PowerShell): `Get-FileHash <file> -Algorithm SHA256`
Linux / macOS: `sha256sum -c SHA256SUMS-v6.txt`

ROM zip SHA-256: `5c1068d9f91ba087b68f7fd69dfd174a699e7e4e20f3e73fa9508c737fdd502e`

## First-time install (wipes data)

Requires an unlocked bootloader. Unlocking wipes the phone.

1. Settings > About > tap Build number 7x, enable OEM unlocking. Reboot to bootloader.
2. `fastboot flashing unlock` and confirm on the device (wipes data).
3. Flash the images:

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

Full changelog in the release notes and on SourceForge.

## Source

- Device trees, vendor, kernel, hardware: [Larry-ROM-Archive](https://github.com/orgs/Larry-ROM-Archive/repositories)
- ROM base: [Lunaris-AOSP](https://github.com/Lunaris-AOSP)

## Disclaimer

Unofficial software, no warranty. You are responsible for anything that happens to your device. Do not re-share these zips with the signing keys stripped or re-signed builds without saying so; v3 to v6 update cleanly because the keys did not change.
