# MSI GF63 Thin 9RCX — macOS Tahoe 26 OpenCore EFI

OpenCore EFI for the **MSI GF63 Thin 9RCX** running **macOS Tahoe 26.7.3 (25G342)**.

This is a hardware-specific Hackintosh EFI. It is shared as a reference for other
GF63 Thin 9RCX owners, not as a universal OpenCore configuration.

> **Important:** `PlatformInfo > Generic` is intentionally blank in this repository.
> Generate your own SMBIOS (serial, MLB, SystemUUID and ROM) before using iServices.
> Never use another person's serial number.

## Hardware

| Component | Model |
|---|---|
| Laptop | MSI GF63 Thin 9RCX |
| CPU | Intel Core i5-9300H |
| iGPU | Intel UHD Graphics 630 |
| dGPU | NVIDIA GTX 1050 Ti Max-Q (disabled in macOS) |
| RAM | 24 GB DDR4 |
| Storage | 128 GB M.2 SATA SSD (macOS) + 1 TB 2.5" SATA SSD |
| Wi-Fi / Bluetooth | Broadcom BCM94352Z (Lenovo Lite-On WCBN802B (04X6020) (E Key) (BT 4.0)) (BCM20702A0 Bluetooth) |
| Audio | Realtek ALC269 |
| SMBIOS | MacBookPro16,3 |

## Tested software

- macOS Tahoe 26.7.3 (25G342)
- OpenCore 1.0.8
- Lilu 1.7.3
- AppleALC 1.9.9
- WhateverGreen 1.7.2
- VirtualSMC 1.3.9
- AirportBrcmFixup 2.2.2
- BrcmPatchRAM3 / BrcmFirmwareData 2.7.3
- BlueToolFixup 2.7.2 (custom fork with `-btlfxchipsetdetection`)
- SimpleHDA 1.0.2
- BrightnessKeys 1.0.4
- VoodooPS2 2.3.8
- VoodooI2C 2.9.1

## What works

- OpenCore picker (5 second timeout) and macOS boot
- Intel UHD 630 graphics acceleration and internal display
- Brightness with **Fn+Up / Fn+Down**
- Internal speakers and microphone (SimpleHDA + AppleALC)
- Wi-Fi 5 GHz (BCM94352Z with OCLP root patches)
- Bluetooth, AirPods, AirDrop and Handoff
- Continuity Camera (iPhone)
- Sleep / wake, lid close and battery management
- Keyboard, trackpad and gestures
- Windows dual boot from the OpenCore picker

## Known limitations

- **DRM / FairPlay does not work reliably.** Apple TV, protected movies and some
  streaming services will not play. Use Chrome/Edge with Widevine SD or another
  Apple device.
- Universal Clipboard works iPhone → Mac, but not Mac → iPhone in my testing.
- iPhone Mirroring / iPhone widgets are not supported (no T2/Apple Silicon and
  regional limitations).
- Wi-Fi root patches must be reapplied after macOS updates.
- A Hackintosh is not an official Mac. Keep backups before updating anything.

## Installation

1. **Back up** your current EFI and macOS installation.
2. Copy the `EFI` folder to the EFI system partition (ESP) of the target disk.
3. Generate a new SMBIOS with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS):
   - Model: `MacBookPro16,3`
   - Fill `SystemSerialNumber`, `MLB`, `SystemUUID` and `ROM` in
     `PlatformInfo > Generic`.
   - Use your own `en0` MAC address (12 hex characters, no separators) for `ROM`,
     or a generated value.
4. Boot from a USB stick first and test before replacing your internal EFI.
5. Apply the OpenCore Legacy Patcher Wi-Fi root patches for BCM94352Z on Tahoe.
6. Optionally install the SimpleHDA HAL package matching the included
   `SimpleHDA.kext` release, then reboot.
7. Verify audio, Bluetooth, Wi-Fi, brightness, sleep/wake and the OpenCore picker.

## Notes for this machine

- `-igfxblr` is used for the Coffee Lake backlight/black-screen fix.
- `-vi2c-force-polling` is used for the I2C trackpad.
- `-amfipassbeta` is required for the current root-patch setup.
- `DisableLinkeditJettison` must stay enabled for SimpleHDA.
- `SSDT-MSI-FNKEY.aml` maps the MSI brightness PS/2 scan codes `e077` / `e078`
  to ADB `0x6b` / `0x71`.
- `SSDT-MSI-FNKEY.aml` and `BrightnessKeys.kext` are both required for Fn+Up/Down.
- `BlueToolFixup.kext` is a custom 2.7.2 fork with `-btlfxboardid` and
  `-btlfxchipsetdetection`. The included build is a DEBUG build; it is kept
  because the stock release does not contain the chipset-detection patch.
  Do not replace it with the stock release if you need the BCM20702A0 →
  BCM_20702A3 chipset detection and AirDrop.
- `btlfx-product-name` is set to `Broadcom Bluetooth 4.0 USB` in NVRAM.
- The included `SimpleHDA.kext` is 1.0.2. The HAL package is not stored in the
  EFI; install it separately if you want the HAL path.

## Credits

This EFI would not exist without the work of:

- [Acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, AppleALC,
  WhateverGreen, VirtualSMC, AirportBrcmFixup, BrcmPatchRAM, BrightnessKeys,
  RestrictEvents, VoodooPS2.
- [Dortania](https://dortania.github.io/) — OpenCore install and post-install guides.
- [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher) —
  Wi-Fi root patches for Broadcom cards on Tahoe.
- [laobamac](https://github.com/laobamac/SimpleHDA) — SimpleHDA.
- [CommandMaker](https://github.com/CommandMaker) and
  [trueToastedCode](https://github.com/trueToastedCode) — BlueToolFixup
  chipset-detection fork.
- [RehabMan](https://github.com/RehabMan) — VoodooPS2 and ACPI debugging work.
- [1Revenger1](https://github.com/1Revenger1/ECEnabler) — ECEnabler.
- [USBToolBox](https://github.com/USBToolBox) — USB mapping tools.
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) — I2C trackpad stack.
- [Mieze](https://github.com/Mieze/RTL8111_driver_for_OS_X) — RealtekRTL8111.

See [NOTICE.md](NOTICE.md) for third-party files and licensing notes.

## Disclaimer

This repository is not affiliated with Apple. macOS is Apple software. Some files
in this EFI are Apple proprietary binaries included only for interoperability with
hardware owned by the author. See [NOTICE.md](NOTICE.md).

No warranty is provided. Use at your own risk.
