<p align="center">
  <img src="assets/106-zero-icon-256.png" width="128" height="128" alt="106 Zero Icon" />
</p>

# CardputerZero 106 Zero — Releases

**12-Voice Roland Juno-106 Analog Modeling Synthesizer for M5Stack CardputerZero (APPLaunch)**

Built on the authentic [PatttF/fm-106](https://github.com/patttf/fm-106) DSP engine, featuring all **128 original 1984 Roland Juno-106 factory patches** (`A11`–`B88`), **32 user patch slots** (`U01`–`U32`), **Stereo BBD Chorus**, **Vintage Tape FX**, **Roland Dimension D**, **1980s Shimmer Reverb**, **Arpeggiator**, **Alesis V61 UI NAV & Relative Edge-Coasting Knobs**, **CardputerZero mini-keyboard support**, and native **DAW Zero** hosting.

---

## Latest Release: `v1.0.0`

- **Debian Package (ARM64)**: [`releases/v1.0.0/106-zero_1.0.0-m5stack1_arm64.deb`](releases/v1.0.0/106-zero_1.0.0-m5stack1_arm64.deb)
- **Checksums**: [`releases/v1.0.0/SHA256SUMS.txt`](releases/v1.0.0/SHA256SUMS.txt)

### Quick Install on CardputerZero
```bash
wget https://raw.githubusercontent.com/adrianomoraes/CardputerZero-106Zero_release/main/releases/v1.0.0/106-zero_1.0.0-m5stack1_arm64.deb
sudo apt install ./106-zero_1.0.0-m5stack1_arm64.deb
```
`APPLaunch.service` restarts automatically and **106 Zero** appears in the CardputerZero launcher.

---

## Key Features
- **12-Voice Polyphonic Juno-106 Engine**: `Mono Unison`, `Poly I`, `Poly II`, DCO (`16'/8'/4'`, Pulse/PWM, Saw, Sub, Noise, LFO), 4-mode HPF, self-oscillating IR3109 VCF, NEC D7811G ADSR, calibrated VCA.
- **Original 128 Juno-106 Factory Patches + 32 User Slots**: Bank A (`A11–A88`), Bank B (`B11–B88`), and User (`U01–U32`).
- **Vintage FX Chain**: Stereo BBD Chorus (`OFF / I / II / I+II`), Vintage Tape FX, Roland Dimension D (`Mode I–IV`), 1980s Stereo Shimmer Reverb, and Arpeggiator.
- **Alesis V61 Hands-Free Control**:
  - **Button 1 (`CC 48`) = UI NAV Mode**: `K1` Tabs, `K2` Rows, `K3` Values (with 5% center-stop accelerator for large lists), `K4` Subtabs.
  - **Live Mode (Button 1 OFF)**: `K1–K4` (`VCF Cutoff`, `VCF Reso`, `VCF Env Mod`, `Env Release`) use **relative deltas + velocity-matched edge coasting** (zero parameter jumps on patch change).
  - **Button 2 (`CC 49`)**: Cycle Stereo BBD Chorus.
  - **Button 3 (`CC 50`) / Button 4 (`CC 51`)**: Select & toggle Quick-FX (`ARP → HLD → TAP → DIM → REV`).
- **CardputerZero Mini-Keyboard**: Playable keyboard (`Q–I` + `2, 3, 5, 6, 7`, `[`/`]` octave `C2–C6`), `Tab` tabs, `1–4` subtabs, `Z/C/F/X` + arrows, `Space` audition, Tap `ESC` Panic, Hold `ESC` Exit.
- **DAW Zero Native Hosting**: Launch `106Zero` directly inside **DAW Zero** (`MID 1` / `MID 2`) with PipeWire `INST BUS` stereo audio and live parameter controls.

---

## Documentation
- **[User Manual](MANUAL.md)** — Complete guide to UI tabs, Alesis V61 controls, mini-keyboard shortcuts, audio/MIDI setup, and DAW Zero hosting.
- **[Changelog](CHANGELOG.md)** — Full version history.

## License
Distributed under **GPL-3.0-only** ([LICENSE](LICENSE)). DSP engine and factory patches adapted from [PatttF/fm-106](https://github.com/patttf/fm-106).
