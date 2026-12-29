<div align="center">

<!-- Backdrop / Hero Thumbnail -->
<p>
  <img src="docs/assets/hero.png" alt="Rift — Drag across the edge between Windows and Android" width="100%" />
</p>

<!-- Logo & Title -->
<img src="docs/assets/logo.png" alt="Rift Logo" width="96" height="96" />

# Rift Releases

**Drag across the edge. Private, high-speed local file transfer between Windows and Android.**

*Zero cloud · Zero account · Zero telemetry · AES-256-GCM encrypted over your local Wi-Fi*

<p>
  <a href="https://github.com/yashpatil2005/rift-release/stargazers"><img src="https://img.shields.io/github/stars/yashpatil2005/rift-release?style=for-the-badge&logo=github&color=f6f6f7&labelColor=0e0e11" alt="GitHub Stars" /></a>
  <a href="https://github.com/yashpatil2005/rift-release/releases/latest"><img src="https://img.shields.io/github/v/release/yashpatil2005/rift-release?style=for-the-badge&color=84e6ac&labelColor=0e0e11&label=Latest" alt="Latest Release" /></a>
  <a href="https://github.com/yashpatil2005/rift-release/releases"><img src="https://img.shields.io/github/downloads/yashpatil2005/rift-release/total?style=for-the-badge&color=5ec0ff&labelColor=0e0e11&label=Downloads" alt="Total Downloads" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Android-10%2B%20(API%2029--35)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 10+" />
  <img src="https://img.shields.io/badge/Encryption-AES--256--GCM-111114?style=flat-square" alt="AES-256-GCM" />
  <img src="https://img.shields.io/badge/Parallel-4%20Streams%20%C3%97%204%20MiB-111114?style=flat-square" alt="4 Parallel Streams" />
</p>

<p>
  <a href="#-download-latest-release"><strong>Download</strong></a> ·
  <a href="#-features"><strong>Features</strong></a> ·
  <a href="#-how-it-works"><strong>How It Works</strong></a> ·
  <a href="#-quick-start"><strong>Quick Start</strong></a> ·
  <a href="CHANGELOG.md"><strong>Changelog</strong></a> ·
  <a href="PRIVACY.md"><strong>Privacy</strong></a>
</p>

</div>

---

> **Official distribution repository.** This repo hosts ready-to-install Windows (`.exe`) and Android (`.apk`) builds, release notes, and SHA-256 checksums. Source code is kept private for now.

## 📦 Download Latest Release

Get both installers from [**GitHub Releases (v0.6.1)**](https://github.com/yashpatil2005/rift-release/releases/latest):

| Platform | Version | Installer | Size | SHA-256 |
| :--- | :---: | :--- | ---: | :--- |
| **Windows 10 / 11 (x64)** | `v0.6.1` | [**`Rift-Setup-0.6.1-x64.exe`**](https://github.com/yashpatil2005/rift-release/releases/download/v0.6.1/Rift-Setup-0.6.1-x64.exe) | `159,962,320 B` (~152.6 MiB) | `D006BE2495C1C8D95472E983018566CFC8C0BE10B75388A20FB2DC945E6817E9` |
| **Android 10+ (API 29–35)** | `v0.6.0` | [**`Rift-Android-0.6.0.apk`**](https://github.com/yashpatil2005/rift-release/releases/download/v0.6.1/Rift-Android-0.6.0.apk) | `938,644 B` (~917 KiB) | `37B733E4464B08EBDF49C0BFA7C78637D4E9F31886891FE3C027027BD4FE183A` |

> **Per-user install · No admin rights required on Windows.** Verify file integrity with [`SHA256SUMS.txt`](https://github.com/yashpatil2005/rift-release/releases/download/v0.6.1/SHA256SUMS.txt). Because these are independent development builds without paid EV code-signing certificates, Android uses a self-signed development key and Windows SmartScreen may show an unrecognized publisher warning.

---

## ✨ Features

- **Edge-to-Edge Portal Drag:** Drag photos, PDFs, 4K videos, and files directly across your screen edge — **left edge on Android**, **right or top edge on Windows**.
- **High-Speed 4-Stream Parallel Transfer:** `8 MiB` blocks striped across `4 × 4 MiB` concurrent **AES-256-GCM** encrypted streams (**`71.4 MB/s`** measured loopback benchmark; real Wi-Fi speeds vary by router and signal).
- **Windows 11 Native Context Menu & Share Panel:** Right-click any file directly at the top level (**Share to my phone** — no *"Show more options"* needed), or send from the Windows 11 **Share** panel with a flying-card portal animation.
- **Android Share Sheet & Background Sync:** Share straight from any app using **Share → Rift** with a translucent notch/punch-hole portal animation. Transfers keep running in the background with live MB/s notifications.
- **Direct Auto-Save:** Incoming files save straight to `Downloads\Rift` (Windows) and `Downloads/Rift` (Android) — no manual Save tap.
- **Custom Windows Setup:** Sharp-box glowing installer with install-location picker, live progress, cancel support, and clean in-place upgrades preserving your paired phone and settings.
- **Private & Local-Only:** One-time QR pairing, automatic local network reconnect, zero cloud servers, zero accounts, zero tracking.

---

## 🏗 How It Works

<p align="center">
  <img src="docs/assets/architecture.svg" alt="How Rift Works" width="100%" />
</p>

---

## 🖼 Showcase

| Windows Setup (`v0.6.1`) | Brand Identity |
| :---: | :---: |
| <img src="docs/assets/installer-preview.png" alt="Rift Windows Setup Preview" width="100%" /> | <img src="docs/assets/brand-identity.png" alt="Rift Brand Identity" width="100%" /> |

---

## 🚀 Quick Start

1. Download and run **`Rift-Setup-0.6.1-x64.exe`** on Windows 10/11 (x64) and install **`Rift-Android-0.6.0.apk`** on Android 10+.
2. Connect both devices to the same **private** Wi-Fi network. Allow Windows Firewall access on **Private networks** if prompted.
3. Open **Rift** on Windows, then open **Rift** on Android → tap **Pair PC** → scan the QR code shown on Windows.
4. **Phone → PC:** Hold any photo/file and drag to the glowing left edge — or share from any Android app via the **Share Sheet**.
5. **PC → Phone:** Drag files to your **right** (or **top**) screen edge, right-click → **Share to my phone**, or use the Windows 11 **Share** panel.

### Windows Settings
- **Start with Windows** (quiet system tray launch)
- **Send from portal edge** toggle (works even when the Android app is in the background)
- **Portal position:** `Right edge` or `Top edge`
- **Windows 11 menu & Share:** Registration status and one-click refresh

---

## ⚠️ Compatibility & Limits

- **File size:** Up to **2 GiB** per file with known size; up to **50** Android items per batch.
- **Network:** Trusted private IPv4 Wi-Fi only. Public Wi-Fi isolation, VPNs, or strict firewall profiles may block discovery/transfers.
- **Upgrading Android:** If you previously installed a build signed with a different key, uninstall the old APK first. Builds from this release line upgrade in place.
- **Feedback / Bugs:** Please open an issue on [**Issues**](https://github.com/yashpatil2005/rift-release/issues).

---

## 📄 Privacy, Notices & Support

- Read [**PRIVACY.md**](PRIVACY.md) for encryption, pairing-key handling, and security notes.
- Read [**CHANGELOG.md**](CHANGELOG.md) for version history.
- Third-party runtime notices are listed in [**NOTICES.txt**](NOTICES.txt).

<div align="center">

### ⭐ If Rift saves you a cable, consider starring this repo!

<a href="https://github.com/yashpatil2005/rift-release/stargazers"><img src="https://img.shields.io/github/stars/yashpatil2005/rift-release?style=social" alt="Star Rift Releases" /></a>

</div>
