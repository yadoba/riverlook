# RiverLook

**Fast, lightweight desktop photo viewer and 3D spatial gallery in pure Rust by [Yadoba Studio](https://yadoba.com).**

[![Official Website](https://img.shields.io/badge/website-riverlook.yadoba.com-0052b4?style=for-the-badge)](https://riverlook.yadoba.com)
[![Download Latest](https://img.shields.io/badge/release-v1.0.0-0284c7?style=for-the-badge)](https://github.com/yadoba/riverlook/releases/tag/v1.0.0)
[![Interactive 3D Demo](https://img.shields.io/badge/try_online-Live%20WASM%20Demo-0ea5e9?style=for-the-badge)](https://riverlook.yadoba.com/#hero-demo)
[![License](https://img.shields.io/badge/license-LGPL--3.0%20%2F%20MIT-101622?style=for-the-badge)](LICENSE)

RiverLook is a native cross-platform photo viewer and format converter built with Rust (`eframe` / `egui`). It starts in under 30 ms without Electron or WebView2, decodes iPhone HEIC and DSLR formats offline, and includes four interactive 3D gallery modes.

![RiverLook v1.0.0 Desktop Interface](https://riverlook.yadoba.com/assets/hero-riverlook-ui.png?v=1.0.0)

---

## Key Highlights

- **Instant Launches (< 30 ms):** Native GPU-accelerated rendering (OpenGL, DirectX 12/11, Vulkan, Metal) with a clean, distraction-free dark-mode interface and zero idle GPU spin.
- **Built-In iPhone HEIC & Modern Formats:** Decodes `.heic`, `.heif`, `.avif`, `.webp`, `.hdr`, `.exr`, `.tiff`, and more out of the box using dynamically linked LGPL-3.0 `libheif` + `libde265` — no Microsoft Store codec extensions needed.
- **4 Interactive 3D Gallery Looks:**
  - **Sphere:** Fibonacci sphere distributing photos across a 3D globe.
  - **Hyper Star:** High-speed starfield flight through your photo folder.
  - **River:** Smooth harmonic river stream with drifting photo tiles.
  - **Whale:** Ocean whale silhouette streaming photos from tail to spray.
- **Slideshow & Fullscreen (`F11`):** Customizable playback intervals (`2s`, `3s`, `5s`, `8s`, `10s`), looping, and auto-hiding HUD controls.
- **Quick Format Conversion (`Ctrl+E`):** Export any open image to `JPEG`, `PNG`, `WebP`, `AVIF`, `BMP`, or `TIFF`.
- **EXIF & Metadata Inspector (`I`):** View camera model, lens, shutter speed, aperture, ISO, focal length, and copyable EXIF tags.
- **100% Offline & Private:** Zero telemetry, zero analytics, and zero network requests. Your photos never leave your computer.

---

## Downloads & Installation (v1.0.0)

Prebuilt binaries are published for **Windows**, **Linux**, and **macOS** on the [Releases Page](https://github.com/yadoba/riverlook/releases/tag/v1.0.0) and at [riverlook.yadoba.com](https://riverlook.yadoba.com/#download).

### Windows 10 / 11 (64-bit)

- **Windows Installer:** [`RiverLook-v1.0.0-Setup.exe`](https://github.com/yadoba/riverlook/releases/download/v1.0.0/RiverLook-v1.0.0-Setup.exe)
  - Full installer with Start Menu/Desktop shortcuts, *"Open with RiverLook"* Explorer context menu, and shell thumbnail provider for 22 image formats.
- **Portable Archive:** [`RiverLook-v1.0.0-Portable.zip`](https://github.com/yadoba/riverlook/releases/download/v1.0.0/RiverLook-v1.0.0-Portable.zip)
  - Zero-install bundle. Extract and run `riverlook.exe` from any folder or USB drive.

### Linux (x86_64)

- **Debian / Ubuntu:** [`RiverLook-v1.0.0-amd64.deb`](https://github.com/yadoba/riverlook/releases/download/v1.0.0/RiverLook-v1.0.0-amd64.deb)
- **Fedora / RHEL / openSUSE:** [`RiverLook-v1.0.0-x86_64.rpm`](https://github.com/yadoba/riverlook/releases/download/v1.0.0/RiverLook-v1.0.0-x86_64.rpm)
- **Prebuilt Tarball:** [`RiverLook-v1.0.0-Linux-x86_64.tar.gz`](https://github.com/yadoba/riverlook/releases/download/v1.0.0/RiverLook-v1.0.0-Linux-x86_64.tar.gz)
  - Native Wayland & X11 support with automatic `.desktop` and icon registration.

### macOS (Apple Silicon)

- **Apple Silicon (M1–M4):** [`RiverLook-v1.0.0-macOS-arm64.tar.gz`](https://github.com/yadoba/riverlook/releases/download/v1.0.0/RiverLook-v1.0.0-macOS-arm64.tar.gz)
  - Native ARM64 build for macOS 12 Monterey and newer.

### Checksum Verification

Download [`SHA256SUMS.txt`](https://github.com/yadoba/riverlook/releases/download/v1.0.0/SHA256SUMS.txt) and verify:

```bash
sha256sum -c SHA256SUMS.txt
```

---

## Supported Image Formats

| Category | Extensions |
| :--- | :--- |
| **Standard Web & Photography** | `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`, `.bmp`, `.ico` |
| **Next-Gen & Mobile** | `.heic`, `.heif`, `.hif`, `.avif` |
| **High Dynamic Range (HDR)** | `.hdr`, `.exr` |
| **Professional & Print** | `.tif`, `.tiff`, `.tga`, `.qoi` |
| **Netpbm Portable Graphics** | `.pnm`, `.pbm`, `.pgm`, `.ppm`, `.pam` |

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+O` / `Cmd+O` | Open photo |
| `Ctrl+E` / `Cmd+E` | Export / Convert format |
| `Ctrl+,` / `Cmd+,` | Open Settings |
| `Left` / `Right` | Previous / Next photo in folder |
| `Mouse Wheel` / `+` / `-` | Zoom in / out around cursor |
| `Double Click` | Toggle Fit-to-Window and 1:1 (100%) |
| `F` / `1` | Fit to window / 1:1 actual pixels |
| `I` | Toggle EXIF & Metadata Inspector |
| `F5` / `F11` | Start slideshow / Toggle fullscreen |

---

## Support & Feedback

- **Report a Bug:** [Open an Issue](https://github.com/yadoba/riverlook/issues/new?template=bug_report.md)
- **Request a Feature:** [Open a Feature Request](https://github.com/yadoba/riverlook/issues/new?template=feature_request.md)
- **Contact:** [riverlook@mailbox.org](mailto:riverlook@mailbox.org)

---

## License & Attribution

- **RiverLook Application:** © 2026 [Yadoba Studio](https://yadoba.com) (`yadoba.com`). See [LICENSE](LICENSE) for full terms.
- **Third-Party Open-Source Components:** Dynamically links `libheif` and `libde265` under **LGPL-3.0**. Users may replace `heif.dll`/`libheif.so` and `libde265.dll`/`libde265.so` with compatible builds. See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) for complete notices.
