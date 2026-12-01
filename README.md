# Mini PC Desktop Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-12-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Mini PC Desktop Intel** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Acer Veriton ES2735G** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Acer-Veriton-ES2735G-EFI.7z) · [Details](https://ocboot.com/acer-veriton-es2735g-efi/) |
| **ASUS VC66-C** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/ASUS-VC66-C-EFI.7z) · [Details](https://ocboot.com/asus-vc66-c-efi/) |
| **ASUS VC66-C2** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/ASUS-VC66-C2-EFI.7z) · [Details](https://ocboot.com/asus-vc66-c2-efi/) |
| **Beelink GTi12 Ultra** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Beelink-GTi12-Ultra-EFI.7z) · [Details](https://ocboot.com/beelink-gti12-ultra-efi/) |
| **ECS SF110** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/ECS-SF110-EFI.7z) · [Details](https://ocboot.com/ecs-sf110-efi/) |
| **Epson ST190E** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Epson-ST190E-EFI.7z) · [Details](https://ocboot.com/epson-st190e-efi/) |
| **Gigabyte GB-BRi5H** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Gigabyte-GB-BRi5H-EFI.7z) · [Details](https://ocboot.com/gigabyte-gb-bri5h-efi/) |
| **Gigabyte GB-BXi7-5500** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Gigabyte-GB-BXi7-5500-EFI.7z) · [Details](https://ocboot.com/gigabyte-gb-bxi7-5500-efi/) |
| **Minisforum U820** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Minisforum-U820-EFI.7z) · [Details](https://ocboot.com/minisforum-u820-efi/) |
| **MSI H310M** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/MSI-H310M-EFI.7z) · [Details](https://ocboot.com/msi-h310m-s03-efi/) |
| **ZOTAC ZBOX Magnus EK71060** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/ZOTAC-ZBOX-Magnus-EK71060-EFI.7z) · [Details](https://ocboot.com/zotac-magnus-ek71060-efi/) |
| **ZOTAC ZBOX-ECM73070C** | - | - | macOS | [Download 7z](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases/download/latest/ZOTAC-ZBOX-ECM73070C-EFI.7z) · [Details](https://ocboot.com/zotac-ecm73070c-efi/) |

## Model Notes & BIOS Settings

### Acer Veriton ES2735G

Acer mini PC, motherboard: Acer B36H4 AI DCH.

Supports dual-display output via HDMI and VGA.

### ASUS VC66-C

Install using HDMI output (DP port also works normally). USB and Type-C ports (including the port occupied by the BCM4360 wireless card) have completed USB port mapping.

BIOS Settings: make sure to enable XHCI Hand-off under USB settings.

### ASUS VC66-C2

ASUS VC66 mini PC (10th-gen), installed with iGPU via DP cable (HDMI untested).

Because there are too many USB ports, the rear Type-C port and one USB 3 port were dropped from the port mapping; all other ports work.

In BIOS, remember to enable XHCI Hand-off under USB settings.

### ECS SF110

ECS mini PC with 6th-gen CPU, supports up to macOS Monterey 12.

Since no DP cable was available during installation, direct DP without adapters should be supported based on current status. The HDMI port has no output and cannot display; VGA works normally and was used during installation.

A DP-to-HDMI adapter cable was tried during installation (as the monitor lacked a DP port), resulting in a black screen on boot.

### Epson ST190E

Installed using the HDMI port; DP was not tested, though it should normally work.

Audio uses layout-id 5 for the ALC662 codec; you can try other IDs (AppleALC layout IDs can be found online).

### Gigabyte GB-BRi5H

i5-10210U GIGABYTE GB-BRi5H desktop EFI for Big Sur.

### Gigabyte GB-BXi7-5500

This unit has an aftermarket Intel wireless card installed; Wi-Fi and Bluetooth work, though Bluetooth sometimes disappears after a reboot.

In BIOS CPU Configuration, disable CFG Lock, set DVMT Pre-Allocated to 128MB, and use the HDMI port during installation.

### Minisforum U820

Theoretically compatible with both i5-8259U and i5-8279U CPU configurations; installed on the i5-8279U variant. Note that the wireless card was replaced with a native/OOB Broadcom card.

Supports both HDMI and DP output.

### MSI H310M

Custom mini PC build based on the H310M-S03 motherboard and Xeon E-2176M (UHD P630 iGPU).

Direct HDMI connection to the monitor is recommended; adapters such as HDMI-to-DVI are not recommended. Overall operation is stable and smooth, and the UHD P630 iGPU configuration can serve as a reference for the same platform.

### ZOTAC ZBOX Magnus EK71060

i7-7700HQ ZOTAC ZBOX Magnus EK71060 desktop EFI for High Sierra.

### ZOTAC ZBOX-ECM73070C

i7-10700 ZOTAC ZBOX-ECM73070C desktop EFI for Ventura.

This mini PC has a Killer E3000 Ethernet controller, which is unsupported.

Equipped with a BCM94352 wireless card for Wi-Fi and Bluetooth.

In BIOS, make sure to disable CSM (Legacy Boot) and enable XHCI Hand-off under USB settings.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Mini-PC-Desktop-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
