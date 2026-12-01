# Changelog — 106 Zero

All notable changes to **CardputerZero 106 Zero** are documented in this file.

## [1.0.1] — 2026-12-01

### Fixed
- **Zero Dropped `Note-Off` Under Heavy Knob + Chord Bursts**:
  - Decoupled the ALSA MIDI input thread from `dsp_mtx_` using a non-blocking MIDI → Audio DSP command queue drained at the start of every audio block.
  - Increased the ALSA sequencer kernel input FIFO to **2048 events** (`snd_seq_set_client_pool_input`) and switched from 2 ms polling to instant `poll()` wakeup with `-ENOSPC` recovery and idle-only hot-plug rescanning.
  - Hardened `juno_dsp_key_off()` to guarantee every voice matching a released MIDI note transitions cleanly into `FM106_ENV_RELEASE`.
- **1:1 DAW Zero Hosted MIDI Parity & Live UI Sync**:
  - When running in `--headless` (`DAWZERO_HOSTED=1`) mode, incoming MIDI `CC 20–23` (`VCF Cutoff`, `VCF Reso`, `VCF Env Mod`, `Env Release`) apply exact absolute `0..127` values matching DAW Zero's `MID → M1/M2` subtab (and deterministic MIDI CC automation), and `CC 48` no longer hijacks `106Zero` while navigating DAW Zero.
  - Added immediate `VAL|...` push over `DAWZERO_CTRL_SOCK` on every MIDI-driven change (knobs, buttons, pads, standard CCs `71/72/73/74/91/93`, and Program Change) so DAW Zero's instrument subtab updates in real time.

### Added
- **Offscreen LVGL Screenshot Mode (`--screenshots <dir>`)**: Generates pixel-exact 320×170 screenshots of all tabs and key subtabs for documentation.

---

## [1.0.0] — 2026-12-01

### Added
- **Authentic Roland Juno-106 DSP Engine**: Ported the `PatttF/fm-106` C99 DSP engine to Linux ARM64 (Cortex-A53 NEON) with **12-voice polyphony** (`Mono Unison`, `Poly I`, `Poly II`), DCO (`16'/8'/4'`, Pulse/PWM, Saw, Sub, Noise, LFO), 4-mode HPF, self-oscillating IR3109 VCF, NEC D7811G ADSR, Stereo BBD Chorus (`OFF / I / II / I+II`), Vintage Tape FX, Roland Dimension D Spatial Widener (`OFF / Mode I–IV`), 1980s Shimmer Reverb, and Arpeggiator.
- **Original 128 Juno-106 Factory Patches + 32 User Slots**: Complete Bank A (`A11 Brass` – `A88 Caverns`) and Bank B (`B11 Strings` – `B88 Owgan`) factory presets built in, plus 32 persistent user slots (`U01` – `U32`) stored in `~/.config/106zero/user_patches.bin`.
- **320×170 LVGL 9.5 Studio UI**: 7-tab sliding ribbon (`PLY | DCO | VCF | ENV | FX | AUD | MID`) with subtabs on every screen, Roland Juno-106 charcoal/blue/red/amber palette, live 24-bar oscilloscope, stereo L/R VU meters, voice counter, CPU meter, and MIDI activity LED.
- **Alesis V61 Workflow**:
  - **Button 1 (`CC 48`) = UI NAV Mode**: `K1` selects main tabs, `K2` selects rows/levels, `K3` adjusts values (with a **5% center-stop quadratic accelerator** on large lists like patches & user slots), `K4` selects subtabs.
  - **Live Mode (Button 1 OFF)**: `K1–K4` (`VCF Cutoff`, `VCF Reso`, `VCF Env Mod`, `Env Release`) operate in **relative delta mode with velocity-matched edge coasting** at physical `0` / `127` stops — zero parameter jumps on patch change.
  - **Button 2 (`CC 49`)**: Cycles Stereo BBD Chorus (`OFF → I → II → I+II`).
  - **Button 3 (`CC 50`) & Button 4 (`CC 51`)**: Button 3 iterates across `ARP → HLD → TAP → DIM → REV`; Button 4 toggles/cycles the selected effect.
  - **Pads (Ch 10, notes 36–43)**: Instant Chorus modes, Arp, Hold, and Prev/Next Patch.
- **CardputerZero Mini-Keyboard Support**: Playable mini-keyboard (`Q–I` + `2, 3, 5, 6, 7`, `[`/`]` octave `C2–C6`), `Tab`/`Shift+Tab` tabs, `1–4` subtabs, `Z/C/F/X` + arrow navigation, Spacebar audition, and per-key release tracking.
- **Musical Semitone Pitch Bend**: Fixed upstream pitch-bend scaling to true semitone math (`0..12` semitones) with a panel-persistent **±2 semitone** default that leaves centered pitch untouched.
- **DAW Zero Native Hosting (`--headless`)**: Full `DAWZERO_HOSTED` / `DAWZERO_CTRL_SOCK` support with PipeWire `INST BUS` audio routing and live DAWZero controls (`Bank`, `Patch`, `VCF Cutoff`, `VCF Reso`, `VCF Env Mod`, `Env Release`, `BBD Chorus`, `Shimmer Reverb`, `Arpeggiator`).
- **Multi-Device ALSA / PipeWire / USB Audio Engine**: Automatic detection of internal CardputerZero audio and external USB audio interfaces (e.g., M-Audio M-Track Duo), configurable buffer size (`128–1024` frames), and hardware system volume control.
- **Retro Neon Launcher Icon**: Custom `100×100` RGBA PNG icon matching the CardputerZero Zero series (`DX Zero`, `Piano Zero`, `DAW Zero`) with Roland Juno-106 Eurostile numerals and blue/red stripes.

### Fixed
- **Stuck / Hanging Notes**:
  - Fixed ALSA MIDI hot-plug polling so it only reconnects when ports actually change (preventing dropped `Note-Off` messages during 2-second polls).
  - Fixed Sustain / Hold pedal release checking `adsr.stage` instead of `voice.gate`.
  - Added full voice & filter state reset on factory/user patch changes to prevent self-oscillating VCFs or gated voices from carrying across patches.
  - Added duplicate-note sweep on `Note-Off` and exact key-to-note tracking on the CardputerZero mini-keyboard.
