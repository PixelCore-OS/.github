<div align="center">

<img src="https://raw.githubusercontent.com/PixelCore-OS/.github/main/PixelCore_banner.png" alt="PixelCore OS Banner" width="100%" />

# PixelCore OS

*The Pixel experience, stripped to the essentials.*

![Android](https://img.shields.io/badge/Android-17_QPR2-3DDC84?style=flat-square&logo=android&logoColor=white)
![Version](https://img.shields.io/badge/PixelCore_OS-2.5-4285F4?style=flat-square)
![Branch](https://img.shields.io/badge/Branch-17--QPR2-1F2937?style=flat-square&logo=github&logoColor=white)
![Security Patch](https://img.shields.io/badge/Security_Patch-2026--12--05-0F9D58?style=flat-square)

</div>

---

## About

**PixelCore OS** is an aftermarket Android operating system built on **AOSP (Android 17 QPR2)** with select **LineageOS** improvements. It focuses on a clean Pixel-inspired experience, practical customization, strong runtime efficiency, and reliable monthly updates.

### Highlights

- **Pixel-inspired UI & Customization** — Material 3 Expressive design, pure black theme support, adaptive Quick Settings (including expandable vertical sliders), and curated Pixel experience without bloat.
- **Native Rust Subsystems** — Lightweight system services (`Saring`, `Resik`, and `Padat`) for DNS/network responsiveness, maintenance, and memory/storage efficiency.
- **Performance & Security** — Java/dexpreopt optimization enabled out of the box, modern Linux kernel compatibility (`5.4`–`7.3` mainline BPF/netd), and monthly Android security patches.
- **Flexible GMS Tiers** — Built-in package presets (`GMS_PICO`, `GMS_NANO`, `GMS_MINI`, `GMS_FULL`, and `GMS_FULL_TABLET_WIFIONLY`) to fit different device partition layouts.

---

## Getting Started

### Prerequisites

- Linux build host (Ubuntu 22.04 LTS or newer recommended)
- 32 GB+ RAM recommended (or 16 GB RAM with adequate swap)
- 300 GB+ free SSD/NVMe storage
- `repo` and standard [Android build tools](https://source.android.com/docs/setup/start)

### Sync Sources

```bash
repo init -u https://github.com/PixelCore-OS/manifest.git -b 17-QPR2 --git-lfs --depth=1
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

### Build

```bash
. build/envsetup.sh
lunch pixelcore_<codename>-<variant>
mka bacon
```

Supported `<variant>` values: `user`, `userdebug`, `eng`.

> For device bring-up instructions, About Device hardware properties, GMS flags, and a sample `pixelcore_<codename>.mk`, see the [manifest README](https://github.com/PixelCore-OS/manifest).

---

## Officially Supported Devices

| Device | Codename | Maintainer | Since |
| :--- | :--- | :--- | :--- |
| Poco X5 Pro | `redwood` | Rdx55 | 1.0 |
| Poco F6 / Redmi Turbo 3 | `peridot` | kibria5 | 2.2 |
| Redmi Note 13 Pro 5G / Poco X6 5G | `garnet` | kibria5 | 2.2 |
| Moto Edge 70 Fusion | `marvel` | abhix202 | 2.3 |

---

## Repositories & Resources

| Resource | Link |
| :--- | :--- |
| **Manifest** | [PixelCore-OS/manifest](https://github.com/PixelCore-OS/manifest) (`17-QPR2`) |
| **Release Signing Tooling** | [PixelCore-OS/vendor_pixelcore_signing](https://github.com/PixelCore-OS/vendor_pixelcore_signing) |
| **Contributing Guide** | [CONTRIBUTING.md](https://github.com/PixelCore-OS/.github/blob/main/CONTRIBUTING.md) |
| **Security Policy** | [SECURITY.md](https://github.com/PixelCore-OS/.github/blob/main/SECURITY.md) |

---

## Credits

PixelCore OS stands on the work of the open-source Android community, including:

- [Android Open Source Project (AOSP)](https://source.android.com/)
- [LineageOS](https://github.com/LineageOS)
- [PixelOS](https://github.com/PixelOS-AOSP)
- [Yasvara](https://github.com/Yasvara) (Rust system optimizations)
