# 106 Zero — User Manual

**CardputerZero 106 Zero** is a 12-voice Roland Juno-106 analog modeling synthesizer for M5Stack CardputerZero (`APPLaunch`), built on the `PatttF/fm-106` DSP engine with all 128 original Roland Juno-106 factory patches, 32 user slots, stereo BBD chorus, vintage tape FX, Roland Dimension D, 1980s shimmer reverb, arpeggiator, Alesis V61 hands-free control, and native **DAW Zero** hosting.

---

## 1. Installation

### Installing from `.deb` (Recommended)
Copy `106-zero_1.0.1-m5stack1_arm64.deb` to your CardputerZero and run:
```bash
sudo apt install ./106-zero_1.0.1-m5stack1_arm64.deb
```
`APPLaunch.service` restarts automatically and **106 Zero** appears in the CardputerZero launcher.

### Persistent User Files
All user settings and saved user patches live in:
- `~/.config/106zero/config.ini` — selected audio device, buffer size, last patch, master gain, MIDI CC bases & channel filters.
- `~/.config/106zero/user_patches.bin` — 32 user patch slots (`U01`–`U32`).

---

## 2. User Interface Overview (320×170 LVGL 9.5)

### Top Header Bar
- **Sliding 5-Tab Ribbon**: Displays 5 tabs at a time across the 7 tabs: `PLY | DCO | VCF | ENV | FX | AUD | MID`.
- **Mode Badge**: Shows orange **`NAV`** when Button 1 (UI NAV mode) is active, or the active Stereo BBD Chorus mode (`C:0`, `C:I`, `C:II`, `C:12`) in Live Mode.
- **Voice Counter (`V0`–`V12`)**: Real-time active voice count.
- **MIDI LED**: Flashes cyan on incoming MIDI notes, CCs, pitch bend, or program changes.

### The 7 Tabs & Subtabs

| Tab | Subtabs (`K4` in NAV / `1–4` on kbd) | Contents |
| :--- | :--- | :--- |
| **`PLY`** | `BNK A` · `BNK B` · `USER` | Patch browser (`A11–A88`, `B11–B88`, `U01–U32`), 4 live macro bars (`CUT`, `RES`, `ENV`, `REL`), BBD Chorus bar, 24-bar oscilloscope, stereo L/R VU meters, Quick-FX badges (`ARP`, `HLD`, `TAP`, `DIM`, `REV`), keyboard octave (`C2–C6`), CPU %. |
| **`DCO`** | `OSC` · `LFO` | `OSC`: Range (`16'/8'/4'`), Pulse, Saw, Sub On/Level, Noise, PWM Depth/Mode (`LFO`/`MAN`), DCO LFO. `LFO`: LFO Rate, LFO Delay, Voice Mode (`MONO UNI`, `POLY I`, `POLY II`), Bend→DCO, Bend→VCF. |
| **`VCF`** | `VCF` · `BEND` | `VCF`: 4-mode HPF (`0:BOOST`, `1:FLAT`, `2:225Hz`, `3:720Hz`), Cutoff, Resonance, Env Mod, Env Polarity (`+/-`), LFO Mod, Keyboard Track. `BEND`: Bend→VCF, Bend→DCO, Voice Mode. |
| **`ENV`** | `ADSR` · `ARP` | `ADSR`: Attack, Decay, Sustain, Release, VCA Mode (`ENV`/`GATE`), VCA Level. `ARP`: Arp On/Off, Pattern (`UP`, `UP&DN`, `DOWN`), Octaves (`1–3`), Rate, Hold Pedal. |
| **`FX`** | `CHOR` · `TAPE` · `DIM` · `REV` | `CHOR`: Stereo BBD Chorus (`OFF/I/II/I+II`), Voice Mode, VCA Level. `TAPE`: On/Off, Mix, Flutter, Drive. `DIM`: Roland Dimension D Mode (`OFF/I–IV`), Mix, Width, Color. `REV`: Shimmer Reverb On/Off, Mix, Decay, Shimmer Amount. |
| **`AUD`** | `OUT` · `MEM` | `OUT`: ALSA/PipeWire/USB Audio Device selector, System Volume %, Mute, Software Gain %, Buffer Size (`128–1024`), Rescan Audio. `MEM`: User Slot (`U01–U32`), Save Patch, Reload Current Patch. |
| **`MID`** | `PORT` · `MAP` | `PORT`: MIDI Input Port (`ALL` or specific device), V61 Knob CC Base (default `20`), V61 Button CC Base (default `48`), V61 Pads Channel (default `Ch 10`), MIDI Rx Channel (`OMNI` or `Ch 1–16`), Rescan MIDI. `MAP`: Quick reference card for V61 controls. |

---

## 3. Alesis V61 Control Workflow

106 Zero auto-detects and connects to USB MIDI controllers including the **Alesis V61**.

### Button 1 (`CC 48`) — UI NAV Mode
When **Button 1 is ON** (orange `NAV` badge in the header), your 4 rotary knobs navigate the entire synthesizer without touching the CardputerZero keyboard:
- **K1 (`CC 20`)**: Main Tabs (`PLY` → `MID`)
- **K2 (`CC 21`)**: Rows / Levels inside the current tab
- **K3 (`CC 22`)**: Adjust the selected row's value
  - **Center-Stop Accelerator on Large Lists** *(Patches on `PLY`, User Slots on `AUD → MEM`, CC Bases on `MID → PORT`)*:
    - **Middle 5% (`47.5%–52.5%`)**: **STOP** (`K3: STOP (MID)`).
    - **Below 47.5%**: Scrolls backward (`< / << / <<< BACK`), accelerating smoothly from gentle single-stepping near center to fast scrolling at 0%.
    - **Above 52.5%**: Scrolls forward (`FWD > / >> / >>>`), accelerating smoothly from gentle single-stepping near center to fast scrolling at 100%.
    - Nudging out of the center zone and back gives an immediate single-step nudge.
- **K4 (`CC 23`)**: Subtabs inside the current tab (e.g., `BNK A / BNK B / USER` on `PLY`, `CHOR / TAPE / DIM / REV` on `FX`).

### Live Performance Mode (Button 1 OFF)
When **Button 1 is OFF**, `K1–K4` control the 4 primary Juno-106 performance parameters:
- **K1 (`CC 20`)**: `VCF Cutoff`
- **K2 (`CC 21`)**: `VCF Resonance`
- **K3 (`CC 22`)**: `VCF Env Mod`
- **K4 (`CC 23`)**: `Env Release`

**Relative Delta + Velocity-Matched Edge Coasting**:
- Turning a knob adjusts the parameter *relatively* from its current patch value — no sudden jumps after changing patches.
- If the physical knob hits its top (`127`) or bottom (`0`) stop before the synth parameter reaches its limit, the parameter keeps gliding smoothly at the **inferred speed you were rotating the knob** until it reaches `0` / `127`, you pull the knob back, you switch patches, or you enter NAV mode.

### Buttons 2, 3, and 4 (`CC 49–51`)
- **Button 2 (`CC 49`)**: Cycles Stereo BBD Chorus (`OFF → I → II → I+II`) on every press.
- **Button 3 (`CC 50`)**: Iterates the highlighted white-bordered Quick-FX badge on the right panel of `PLY`: `ARP → HLD → TAP → DIM → REV`.
- **Button 4 (`CC 51`)**: Toggles the selected Quick-FX badge ON/OFF (for `DIM`, cycles `OFF → I → II → III → IV → OFF`; for `TAP` and `REV`, automatically sets a musical mix if mix was 0).

### Drum Pads, Pitch Bend, Mod Wheel, Sustain & Program Change
- **Pads (Ch 10, notes 36–43)**: Pads 1–4 = Chorus `OFF / I / II / I+II`, Pad 5 = Arp Toggle, Pad 6 = Hold Toggle, Pad 7 = Prev Patch, Pad 8 = Next Patch. *(Set `V61 Pads Ch` to `OFF` in `MID → PORT` to disable.)*
- **Pitch Bend Wheel**: True musical semitone bending (`±2 semitones` default across all factory patches; zero effect when centered; adjustable `0..12 semitones` via `VCF → BEND → Bend -> DCO`).
- **Mod Wheel (`CC 1`)**: Adds DCO LFO vibrato.
- **Sustain Pedal (`CC 64`)**: Hold / damper sustain.
- **Program Change (`0–127`)**: Instantly recalls factory patches `A11`–`B88`.
- **Standard CCs**: `CC 7` (Master Gain), `CC 74` (Cutoff), `CC 71` (Resonance), `CC 73` (Attack), `CC 72` (Release), `CC 91` (Shimmer Reverb Mix), `CC 93` (BBD Chorus Mode), `CC 120`/`123` (All Notes Off).

---

## 4. CardputerZero Mini-Keyboard Controls

| Key(s) | Action |
| :--- | :--- |
| `Q W E R T Y U I` | Play white keys C D E F G A B C+1 (`PLY` tab) |
| `2 3 5 6 7` | Play black keys C# D# F# G# A# (`PLY` tab) |
| `[` / `]` | Shift mini-keyboard octave (`C2–C6`) on `PLY` tab; cycle subtabs on edit tabs |
| `Space` | Audition current patch on edit tabs (`DCO`, `VCF`, `ENV`, `FX`, `AUD`, `MID`) |
| `Tab` / `Shift+Tab` | Next / Previous main tab |
| `1`–`4` | Select subtab directly on edit tabs (`Shift+1..3` selects Bank `A / B / U` on `PLY`) |
| `F` / `X` or `↑` / `↓` | Move cursor Up / Down |
| `Z` / `C` or `←` / `→` | Decrease / Increase value (`Shift` = coarse step / jump 8 patches) |
| `Enter` | Toggle switch / confirm Save or Rescan |
| `K` / `A` / `H` / `N` | Quick hotkeys: Chorus / Arp / Hold / NAV Mode |
| **Tap `ESC`** | Instant MIDI Panic (All Notes Off) |
| **Hold `ESC` (>600ms)** | Clean exit back to APPLaunch |

---

## 5. Using 106 Zero Inside DAW Zero

1. Open **DAW Zero** and go to the **`MID`** tab.
2. Select subtab **`M1`** or **`M2`**.
3. On Row 0 (**Hosted Inst**), pick **`106Zero`** (`106`) and press **`ENTER`** to launch it in `--headless` mode.
4. DAW Zero automatically binds MIDI to `106Zero` and routes its stereo output into the PipeWire **`INST BUS`**.
5. Adjust **`Bank`**, **`Patch`**, **`VCF Cutoff`**, **`VCF Reso`**, **`VCF Env Mod`**, **`Env Release`**, **`BBD Chorus`**, **`Shimmer Rev`**, and **`Arpeggiator`** right from DAW Zero's instrument panel — or turn your Alesis V61 knobs (`CC 20–23`), buttons, or standard CCs on the highlighted MIDI channel and watch DAW Zero's instrument subtab stay synced in real time!
