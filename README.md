<p align="center">
  <img src="assets/106-zero-icon-256.png" width="128" height="128" alt="106 Zero Icon" />
</p>

# CardputerZero 106 Zero — Releases

**12-Voice Roland Juno-106 Analog Modeling Synthesizer for M5Stack CardputerZero (APPLaunch)**

Built on the authentic [PatttF/fm-106](https://github.com/patttf/fm-106) DSP engine, featuring all **128 original 1984 Roland Juno-106 factory patches** (`A11`–`B88`), **32 user patch slots** (`U01`–`U32`), **Stereo BBD Chorus**, **Vintage Tape FX**, **Roland Dimension D**, **1980s Shimmer Reverb**, **Arpeggiator**, **Alesis V61 UI NAV & Relative Edge-Coasting Knobs**, **CardputerZero mini-keyboard support**, and native **DAW Zero** hosting.

---

## Screenshots (320×170 CardputerZero LCD)

| Play Dashboard (`PLY`) | Oscillator & LFO (`DCO`) | Filter & HPF (`VCF`) |
| :---: | :---: | :---: |
| ![PLY](docs/images/tab-ply.png) | ![DCO](docs/images/tab-dco.png) | ![VCF](docs/images/tab-vcf.png) |

| Envelope & Arp (`ENV`) | Chorus & FX (`FX`) | Shimmer Reverb (`FX → REV`) |
| :---: | :---: | :---: |
| ![ENV](docs/images/tab-env.png) | ![FX](docs/images/tab-fx.png) | ![FX REV](docs/images/tab-fx-rev.png) |

| Audio & Memory (`AUD`) | MIDI Config (`MID`) | Alesis V61 Map (`MID → MAP`) |
| :---: | :---: | :---: |
| ![AUD](docs/images/tab-aud.png) | ![MID](docs/images/tab-mid.png) | ![MID MAP](docs/images/tab-mid-map.png) |

---

## Releases

| Version | Date | Debian Package (ARM64) | Checksums | Highlights |
| :--- | :--- | :--- | :--- | :--- |
| **`v1.0.1`** | 2026-12-01 | [`106-zero_1.0.1-m5stack1_arm64.deb`](releases/v1.0.1/106-zero_1.0.1-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v1.0.1/SHA256SUMS.txt) | **Zero dropped Note-Offs** (non-blocking MIDI→Audio DSP queue, 2048-event ALSA pool, `poll()` wakeup), **1:1 DAW Zero hosted CC parity & live `MID` subtab sync**, and offscreen `--screenshots` mode |
| **`v1.0.0`** | 2026-12-01 | [`106-zero_1.0.0-m5stack1_arm64.deb`](releases/v1.0.0/106-zero_1.0.0-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v1.0.0/SHA256SUMS.txt) | Initial release: 12-voice Juno-106 engine, 128 factory + 32 user patches, BBD Chorus, Tape, Dim-D, Shimmer Reverb, Arp, Alesis V61 UI NAV & relative coasting knobs, DAW Zero hosting |

### Quick Install on CardputerZero
```bash
wget https://raw.githubusercontent.com/adrianomoraes/CardputerZero-106Zero_release/main/releases/v1.0.1/106-zero_1.0.1-m5stack1_arm64.deb
sudo apt install ./106-zero_1.0.1-m5stack1_arm64.deb
```
`APPLaunch.service` restarts automatically and **106 Zero** appears in the CardputerZero launcher.

---

## Documentation
- **[User Manual](MANUAL.md)** — Complete guide to UI tabs, Alesis V61 controls, mini-keyboard shortcuts, audio/MIDI setup, and DAW Zero hosting.
- **[Changelog](CHANGELOG.md)** — Full version history.

## License
Distributed under **GPL-3.0-only** ([LICENSE](LICENSE)). DSP engine and factory patches adapted from [PatttF/fm-106](https://github.com/patttf/fm-106).
