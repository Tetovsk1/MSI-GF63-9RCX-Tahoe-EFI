# Third-party files and licensing notice

This repository is a personal OpenCore configuration for the MSI GF63 Thin 9RCX.
It is not affiliated with Apple Inc.

## Open-source components

The following components are distributed under their own upstream licenses.
Refer to their project pages for the exact license text and source:

- OpenCore, BOOTx64.efi, OpenRuntime.efi, OpenCanopy.efi, ResetNvramEntry.efi
- Lilu, AppleALC, WhateverGreen, VirtualSMC and its plugins
- AirportBrcmFixup, BrcmPatchRAM3, BrcmFirmwareData
- BrightnessKeys, RestrictEvents, VoodooPS2Controller
- VoodooI2C and its plugins
- ECEnabler, USBToolBox, UTBMap
- RealtekRTL8111
- SimpleHDA (laobamac)
- BlueToolFixup chipset-detection fork (CommandMaker / trueToastedCode)

## Apple / vendor files

Some files are proprietary binaries extracted from macOS, OCLP packages or
vendor firmware. They are included only so that the author's own hardware can
boot and work. They remain the property of their respective owners.

Likely proprietary files in this EFI include:

- `EFI/OC/Kexts/IOSkywalkFamily.kext`
- `EFI/OC/Kexts/IO80211FamilyLegacy.kext`
- `EFI/OC/Kexts/AirPortBrcmNIC-Tahoe.kext`
- `EFI/OC/Kexts/SimpleHDA.kext` (contains an AppleHDA payload)
- `EFI/OC/Kexts/BrcmFirmwareData.kext` (Broadcom firmware)
- `EFI/OC/Drivers/apfs_aligned.efi`
- `EFI/OC/Drivers/HfsPlus.efi` (depending on its source)

The optional **SimpleHDA HAL package** is not included in this EFI. It is an
Apple-signed plug-in distributed by the SimpleHDA project; install it from the
official release if you want the HAL path.

If you are a rights holder and want a file removed, please open an issue and it
will be removed promptly.

## Custom files

The `config.plist`, `SSDT-MSI-FNKEY.aml` integration, the sanitized SMBIOS
configuration and this documentation are original work for this machine. They are
provided under the MIT license in [LICENSE](LICENSE), unless a file states
otherwise.

`SSDT-MSI-FNKEY.aml` is based on the MSI GF63 9RCX community work by mykimy and
other MSI Hackintosh contributors.

## No warranty

This software is provided "as is", without warranty of any kind. Installing a
Hackintosh can break your boot, data or macOS installation. Keep backups and test
from a USB drive first.
