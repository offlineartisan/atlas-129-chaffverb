# atlas-129-chaffverb

Unusual hybrid pitch-shift + echo + reverb smearer built with DPF

## Background

Built from [GModal/ChaffVerb](https://github.com/GModal/ChaffVerb) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-129-chaffverb/releases) page:

- **Linux (`x86_64`)**: `atlas-129-chaffverb-linux-x86_64.clap.tar.gz` — extract `atlas-129-chaffverb.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-129-chaffverb-macos-arm64.clap.tar.gz` — extract `atlas-129-chaffverb.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=129 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_129_chaffverb.so` to `atlas-129-chaffverb.clap`.
On macOS, package `target/release/libatlas_129_chaffverb.dylib` into `atlas-129-chaffverb.clap/Contents/MacOS/atlas-129-chaffverb`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
