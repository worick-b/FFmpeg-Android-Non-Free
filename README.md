### `~Should I Stay or Should I Go — Non-Free`

## Features

| Category | Details |
| :--- | :--- |
| **Offline & Ready** | Compiled without network protocols (`--disable-network`). Static binaries packaged as `libffmpeg.so` and `libffprobe.so` (`arm64-v8a` and `armeabi-v7a`, API 28+). |
| **Audio** | `libfdk-aac` (**HE-AAC v2** `aac_he_v2`, `aac_he`, and `aac_lc`), `libopus` (Opus), and `libmp3lame` (MP3). |
| **Video** | `libopenh264` (Software H.264 / AVC under BSD license) and `libvpx` (VP8 and VP9 / WebM). |
| **Native Filters and Formats** | Native decoding for H.265 (HEVC), AV1, AVIF, WebP, MKV, MP4, AVI, OGV, FLAC, WAV, OGG, and WMA. Native video and audio filters (`scale`, `aresample`, `crop`, `fps`, etc.). |
| **It's** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## License & Legal Notice

| Component | License | Details |
| :--- | :--- | :--- |
| **Build Scripts & Workflows** | **MIT License** | Applies to the `.github/workflows` files and repository documentation. |
| **Compiled Binaries (`libffmpeg.so` / `libffprobe.so`)** | **Non-Redistributable** (`--enable-nonfree` / `LGPLv2.1+` base) | Built with `--enable-nonfree` (specifically due to `libfdk-aac`) and without GPL components (`LGPLv2.1+` base). Under FFmpeg's licensing terms, **non-free binaries are not redistributable** and are provided strictly for personal, educational, and local testing purposes. |
| **FFmpeg** | **LGPLv2.1+** | Third-party core library. |
| **Fraunhofer FDK AAC (`libfdk-aac`)** | **Fraunhofer FDK AAC License (non-free)** | Third-party audio codec library. |
| **Cisco OpenH264 (`libopenh264`)** | **BSD 2-Clause License** | Third-party video codec library. |
| **libvpx & libopus** | **BSD 3-Clause License** | Third-party audio/video codec libraries. |
| **LAME (`libmp3lame`)** | **LGPLv2+** | Third-party MP3 encoder library. |
