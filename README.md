# atlas-119-rp2a03-synth

**Expansion pulse** · Layer console pulse, triangle and noise channels.

![Atlas 119 Expansion pulse Japanese Industrial CLAP editor with Duty, Sub, Saw and Hiss controls](docs/screenshot.png)

[More in FM and chiptune](https://github.com/offlineartisan/gedk-atlas#fm-and-chiptune) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [PurpBatBoi/RP2A03_synth](https://github.com/PurpBatBoi/RP2A03_synth) (WTFPL) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Japanese Industrial UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Register-level NES RP2A03 + Konami VRC6 + Sunsoft 5B expansion audio chip emulator

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-119-rp2a03-synth/releases) page:

- **Linux (`x86_64`)**: `atlas-119-rp2a03-synth-linux-x86_64.clap.tar.gz` — extract `atlas-119-rp2a03-synth.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-119-rp2a03-synth-macos-arm64.clap.tar.gz` — extract `atlas-119-rp2a03-synth.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Japanese Industrial** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
