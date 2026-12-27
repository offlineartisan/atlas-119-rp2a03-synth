# atlas-119-rp2a03-synth

Register-level NES RP2A03 + Konami VRC6 + Sunsoft 5B expansion audio chip emulator

## Background

Built from [PurpBatBoi/RP2A03_synth](https://github.com/PurpBatBoi/RP2A03_synth) (WTFPL) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-119-rp2a03-synth/releases) page:

- **Linux (`x86_64`)**: `atlas-119-rp2a03-synth-linux-x86_64.clap.tar.gz` — extract `atlas-119-rp2a03-synth.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-119-rp2a03-synth-macos-arm64.clap.tar.gz` — extract `atlas-119-rp2a03-synth.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=119 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_119_rp2a03_synth.so` to `atlas-119-rp2a03-synth.clap`.
On macOS, package `target/release/libatlas_119_rp2a03_synth.dylib` into `atlas-119-rp2a03-synth.clap/Contents/MacOS/atlas-119-rp2a03-synth`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
