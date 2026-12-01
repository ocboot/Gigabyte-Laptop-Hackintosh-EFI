# Gigabyte Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Gigabyte Laptop** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Gigabyte AERO 15 WB XB KB SB YB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Gigabyte-Laptop-Hackintosh-EFI/releases/download/latest/Gigabyte-AERO-15-WB-XB-KB-SB-YB-EFI.7z) · [Details](https://ocboot.com/gigabyte-aero-15-wb-xb-kb-sb-yb-efi/) |
| **Gigabyte AERO 15X 15W v8** | - | - | macOS | [Download 7z](https://github.com/ocboot/Gigabyte-Laptop-Hackintosh-EFI/releases/download/latest/Gigabyte-AERO-15X-15W-v8-EFI.7z) · [Details](https://ocboot.com/gigabyte-aero-15x-15w-v8-efi/) |
| **Gigabyte AERO 17 SA** | - | - | macOS | [Download 7z](https://github.com/ocboot/Gigabyte-Laptop-Hackintosh-EFI/releases/download/latest/Gigabyte-AERO-17-SA-EFI.7z) · [Details](https://ocboot.com/gigabyte-aero-17-sa-efi/) |
| **Gigabyte AORUS 15G KB SB WB XB YB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Gigabyte-Laptop-Hackintosh-EFI/releases/download/latest/Gigabyte-AORUS-15G-KB-SB-WB-XB-YB-EFI.7z) · [Details](https://ocboot.com/gigabyte-aorus-15g-kb-sb-wb-xb-yb-efi/) |

## Model Notes & BIOS Settings

### Gigabyte AERO 15 WB XB KB SB YB

Hackintosh setup for Gigabyte New Aero 15 XB (10th-gen Comet Lake-H, i7-10750H + RTX 2070, 1080p 144Hz display), dual-SSD dual-boot setup with macOS Ventura 13.6.

Notes: The stock Samsung PM981 primary NVMe SSD is incompatible with macOS, so you must install an additional compatible SSD for macOS (the PM981 can be kept for Windows). Thunderbolt, Ethernet, and Wi-Fi are all working, and nearly all other features work properly.

BIOS Settings: Disable Secure Boot and adjust the boot order (on some models the Secure Boot option is buried in deeper menus; refer to the BIOS setup guide inside the EFI package).

### Gigabyte AERO 15X 15W v8

Hackintosh EFI for Gigabyte AERO 15X V8 (8th-gen Coffee Lake-H, i7-8750H).

The 2025 revision uses a replaced native/OOB Broadcom wireless card with native AirDrop and Handoff support.

Notes: The HDMI port is wired directly to the dGPU and cannot output video in macOS; use the Type-C port for external monitors.

Hackintosh EFI for Gigabyte AERO 15W V8 (i7-8750H + GTX 1060, 1080p 144Hz display).

Two notes: first, rebooting from Windows into macOS causes no audio (shut down and cold-boot directly into macOS to fix); second, when outputting to an external monitor via Type-C, only the external display shows video while the internal screen goes black.

BIOS Settings: Update BIOS to the latest version, disable Secure Boot, and set SATA mode to AHCI.

If there is no direct option to disable Secure Boot in the BIOS: go to BIOS/SECURITY, select ENROLL ALL FACTORY DEFAULT KEYS, then select YES and reboot.

Do NOT use OpenCore's RESET NVRAM function—doing so will cause a black screen. If triggered, re-flash the BIOS from Windows to recover.

### Gigabyte AORUS 15G KB SB WB XB YB

Hackintosh EFI for Gigabyte AORUS 15G WB (10th-gen Comet Lake-H, i7-10875H + RTX 2070)—arguably Gigabyte's strongest 10th-gen laptop for Hackintosh with solid hardware compatibility. The Killer AX1650 wireless card is a rebranded Intel AX card and works properly for both Wi-Fi and Bluetooth. The RTX 2070 dGPU is powerful in Windows but unsupported in macOS; running on the iGPU still performs well.

macOS Sonoma 14 installs easily, and 10th-gen platforms should still support another couple of major macOS releases.

Important Note: The 4K display variant of this model is NOT supported because the BIOS does not allow modifying DVMT Pre-Allocated memory, nor can it be changed via commands. Modding and flashing a custom BIOS might work, but it is still not recommended.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Gigabyte-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
