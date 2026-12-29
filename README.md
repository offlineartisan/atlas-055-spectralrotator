# atlas-055-spectralrotator

**Spectrum wheel** · Rotate a spectrum around a chosen frequency.

![Atlas 055 Spectrum wheel CLAP editor with Rotation, Pivot, Radius and Blend controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [KaixoCode/SpectralRotator](https://github.com/KaixoCode/SpectralRotator) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Frequency spectrum rotator plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-055-spectralrotator/releases) page:

- **Linux (`x86_64`)**: `atlas-055-spectralrotator-linux-x86_64.clap.tar.gz` — extract `atlas-055-spectralrotator.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-055-spectralrotator-macos-arm64.clap.tar.gz` — extract `atlas-055-spectralrotator.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=55 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_055_spectralrotator.so` to `atlas-055-spectralrotator.clap`.
On macOS, package `target/release/libatlas_055_spectralrotator.dylib` into `atlas-055-spectralrotator.clap/Contents/MacOS/atlas-055-spectralrotator`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
