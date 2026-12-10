#### `~Should I Stay or Should I Go — Non-Free`

| Worick B. — FFmpeg 8.1 Android (Non-Free) |
| :--- |
| Precompiled, static `libffmpeg.so` and `libffprobe.so` binaries for Android with `libfdk-aac`, `libopenh264`, `libvpx`, `libopus`, and `libmp3lame` enabled. |

## ✨ Features

| Feature | What it does |
| :--- | :--- |
| **Offline & Static** | Self-contained `libffmpeg.so` and `libffprobe.so` with networking disabled (`--disable-network`). |
| **Audio Codecs** | `libfdk-aac` (`aac_he_v2`, `aac_he`, `aac_lc`), `libopus` (Opus), and `libmp3lame` (MP3). |
| **Video Codecs** | `libopenh264` (H.264 / AVC) and `libvpx` (VP8 / VP9 / WebM). |
| **Disclaimer** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## ⚖️ License & Legal Notice

| Component | License | Notes |
| :--- | :--- | :--- |
| **Compiled Binaries** | **Non-Redistributable** (`--enable-nonfree`) | Built with `libfdk-aac` on an `LGPLv2.1+` base. **Not redistributable** — strictly for personal, educational, and local testing use. |
| **Build Scripts** | **MIT** | Applies to `.github/workflows` and documentation. |
| **FFmpeg Core** | **LGPLv2.1+** | Core multimedia framework. |
| **Fraunhofer FDK AAC** | **FDK AAC (Non-Free)** | `libfdk-aac` audio encoder. |
| **Cisco OpenH264** | **BSD 2-Clause** | `libopenh264` video codec. |
| **libvpx & libopus** | **BSD 3-Clause** | VP8/VP9 and Opus codecs. |
| **LAME** | **LGPLv2+** | `libmp3lame` MP3 encoder. |
