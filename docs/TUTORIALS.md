# LowChord — Complete Documentation & Tutorials

> Complete user manual, instrument & drum kit reference, and step-by-step setup guides for **LowChord** (`com.romram.lowchord`).
> Back to **[README](../README.md)** • **[Download v1.0.0 APK](https://github.com/aziib/lowchord/releases/latest)** • **[Ko-fi](https://ko-fi.com/megaaziib)** • **[PayPal](https://paypal.me/romramgames)** • **[GitHub Sponsors](https://github.com/sponsors/aziib)**

---

## Table of Contents
1. [Installation & Multi-Device Setup](#1-installation--multi-device-setup)
2. [Sound Browser, All 42 Instruments & Live FX](#2-sound-browser-all-42-instruments--live-fx)
3. [Custom Mode & 7×9 Edit Mode (63 Chord Slots)](#3-custom-mode--79-edit-mode-63-chord-slots)
4. [12 Drum Kits, 112 Beat Grooves & Left Analog Expansion](#4-12-drum-kits-112-beat-grooves--left-analog-expansion)
5. [6-Track Stereo Looper, 3-2-1 Count-In & Metronome](#5-6-track-stereo-looper-3-2-1-count-in--metronome)
6. [USB-C MIDI Controller Setup (FL Studio 2025 / Serum 2 / Ableton)](#6-usb-c-midi-controller-setup-fl-studio-2025--serum-2--ableton)
7. [Quick Settings Drawer, Themes & Session Save/Load](#7-quick-settings-drawer-themes--session-saveload)
8. [Play Modes & Right Analog Stick Modes Reference](#8-play-modes--right-analog-stick-modes-reference)
9. [Troubleshooting & FAQ](#9-troubleshooting--faq)

---

## 1. Installation & Multi-Device Setup

### System Requirements
- **OS:** Android 12 or higher (`API 31+`; tuned and tested on Android 16 / `API 36`)
- **Architecture:** `arm64-v8a` (standard Android handhelds & phones) or `x86_64`
- **Audio:** Low-latency native Oboe stereo engine (headphones or wired IEMs recommended for zero Bluetooth latency)

### Dual-Screen Handhelds (Retroid Pocket Duo, AYN Thor, Anbernic DDS, Anbernic RG DS)
1. Enable your device's secondary display mode before opening LowChord.
2. Launch **LowChord**:
   - The **Top Screen (16:9)** displays the Studio Companion (Oscilloscope, FFT Spectrum, Chord HUD, Piano Visualizer, 4 Draggable FX Knobs, 6-Track Looper Monitor).
   - The **Bottom Screen (4:3)** automatically launches as the interactive low-latency 7-pad instrument with the mini-OLED and Gray/Yellow/Red buttons.
3. **Top Screen Quick Touch Shortcuts:** Every indicator on the Top Companion header bar is also touch-interactive and syncs directly to the lower mini-OLED:
   - Tap **`LOWCHORD` logo** → cycle themes (`DARK` → `OLED BLK` → `CREAM`).
   - Tap **`60Hz` / `120Hz` pill** → switch display refresh rate.
   - Tap **`C MAJOR OCT +0`** → step root key (`C` → `C#` → `D` ...).
   - Tap **`01 SAW`** (or **`KIT: ...`**) → step next instrument (or next drum kit in `DRUMS`/`BEAT` mode).
   - Tap **`PLAY • 120 BPM`** → step next play mode (`PLAY` → `STRUM` → `LEAD` → `DRONE` → `ARP` → `REPEAT` → `DRUMS` → `BEAT` → `CUSTOM`).
   - Tap **`BASS`**, **`V.LEAD`**, or **`INV 0`** pills in the Chord HUD → toggle auto-bass, voice leading, or cycle inversions (`0 / 1 / 2`).
   - Tap any row in the **6-Track Looper Monitor** → select that active recording track (`Track 1`–`Track 6`).

### Single-Screen Handhelds (Retroid Pocket Nova, Retroid Pocket 5, AYN Odin)
- When no secondary screen is detected and a physical controller is present, LowChord turns off the companion overhead and runs the 7-pad keypad full-screen on your primary display, with a **`SET`** button in the footer (or the hardware **Back** button) opening the vertical Quick Settings Drawer on top.

### Smartphones (Touch-Only, No Gamepad)
- When neither a secondary screen nor a physical gamepad is detected, LowChord automatically adds:
  - A **Virtual Left Analog Stick** on the left side for 8-way chord modifiers, drum banks/rolls, and beat fills.
  - A **Virtual Speaker** grille accent + dedicated touch **`OCT-`**, **`OCT+`**, and **`SET`** buttons.

---

## 2. Sound Browser, All 42 Instruments & Live FX

| Top Screen (`YELLOW MENU • SOUND (42)`) | Bottom Mini-OLED (`SOUND 40/42`) |
| :---: | :---: |
| ![Sound Browser Top](screenshots/sound_browser_top.png) | ![Sound Browser Bottom](screenshots/sound_browser_bottom.png) |

### How to Browse Instruments
- **Fastest (Home screen):** Press **D-Pad `◀` / `▶`** in any chord mode, or tap the instrument name in the Top Companion header.
- **Full Browser List:** Tap the **Yellow `SOUND FX`** button (or `L2 + X`) to display the live scrollable voice list on the Top Companion and `SOUND XX/42` on the mini-OLED.
  - **D-Pad `◀` / `▶`**: Previous / Next instrument.
  - **D-Pad `▼`** (or `Start`): Randomize instrument + FX settings.
  - **D-Pad `▲`** (or tap **Yellow** again): Switch to the **9-Parameter FX Menu**.
  - Tap the **mini-OLED** (or press `Select` twice) to return to Home.

### Complete 42-Instrument Catalog

#### Authentic Classic Bank (`01–28`)
| # | Voice | Category | # | Voice | Category |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `01` | **Saw** | Analog | `15` | **Vibraph** | Mallet |
| `02` | **Saw Bass** | Analog + Glide + Auto-Bass | `16` | **FM EPiano** | FM Synth |
| `03` | **Piano** | Acoustic | `17` | **Acoustic** | Guitar |
| `04` | **Tine EP** | Electric Piano | `18` | **Harp** | Pluck |
| `05` | **Organ** | Organ | `19` | **Buzz Org** | Organ |
| `06` | **Strings** | Orchestral | `20` | **Humming** | Vocal |
| `07` | **Horns** | Brass | `21` | **Sine** | Analog |
| `08` | **Brass** | Brass | `22` | **FM Wow** | FM Bell |
| `09` | **E Guitar** | Guitar | `23` | **Robbo** | Synth Bass |
| `10` | **Clarinet** | Woodwind | `24` | **Shutter** | Perc Hit |
| `11` | **Flute** | Woodwind | `25` | **Triangle** | Analog |
| `12` | **GrandPno** | Acoustic | `26` | **Square** | Retro 8-Bit |
| `13` | **Retro EP** | Electric Piano | `27` | **SawSquare** | Hybrid |
| `14` | **Vox Ahh** | Vocal | `28` | **Ocean** | Ambient |

#### Unison + Auto-Bass Bank (`29–34`)
| # | Voice | Character |
| :---: | :--- | :--- |
| `29` | **WaveSaw** | Warm 5-oscillator detuned unison saw with lush vibrato/tremolo + auto-bass |
| `30` | **SkyGlide** | Wide soaring unison synth with smooth portamento glide + auto-bass |
| `31` | **PulsePad** | Rhythmic pulsing unison pad with tempo-feel movement + auto-bass |
| `32` | **NeonBass** | WaveSaw paired with a dedicated `-1` octave fat **Saw Bass** layer |
| `33` | **TitanSky** | SkyGlide paired with a dedicated `-1` octave punchy **Square Bass** layer |
| `34` | **GrooveSub** | PulsePad paired with a dedicated `-1` octave deep **Triangle/Sub Bass** layer |

#### Modern Bass Bank (`35–42`)
| # | Voice | Character |
| :---: | :--- | :--- |
| `35` | **RetroBass** | Classic synthwave / 80s Juno-style resonant pluck bass |
| `36` | **CyberBass** | Gritty mid-boosted cyberpunk / electro-industrial unison saw bass |
| `37` | **DubWobble** | Heavy LFO-modulated dubstep wobble bass (beat-synced sweep) |
| `38` | **FastWub16** | Aggressive fast 1/16th dubstep wobble bass |
| `39` | **GrowlBass** | Formant-filtered FM growl bass with snarling mid-range |
| `40` | **Acid303** | Squelchy resonant TB-303 acid bass with glide |
| `41` | **ReeseDnB** | Classic dark detuned Drum & Bass Reese sub/mid bass |
| `42` | **Sub808Bss** | Clean, booming pitched 808 sub bass with punchy attack |

#### Realistic Acoustic, Daft Punk & Talkbox Bank (`43–48`)
| # | Voice | Character |
| :---: | :--- | :--- |
| `43` | **RealPiano** | Concert grand acoustic piano — strictly **zero legato**, crisp felt hammer strike & decaying overtones |
| `44` | **RockGtr** | Overdriven electric rock guitar — crisp pick pluck, tube amp crunch & 4×12 cabinet punch |
| `45` | **AcousGtr** | Steel-string dreadnought acoustic guitar — bright pick pluck & warm wooden body resonance |
| `46` | **Violin** | Real bowed solo violin — rosin bow onset, 3-formant spruce body & delayed natural vibrato |
| `47` | **DaftSynth** | Daft Punk French-house funk synth — punchy Juno/Minimoog saw + PWM stack & brassy filter snap |
| `48` | **Talkbox** | Daft Punk / funk vocal talkbox — buzz-saw carrier through sweeping triple vocal vowel formants |
| `49` | **Ocarina** | Classic *Zelda: Ocarina of Time* ceramic vessel flute — hollow sine, breath chiff & singing 5.1 Hz vibrato |
| `50` | **ColorBass** | Virtual Riot-style melodic Color Bass — aggressive FM growl routed through pitched 3-band chordal resonators + clean sub |

### Sculpting FX (Two Ways)
1. **Top Screen Draggable Rotary Knobs:** Touch and drag **up/down** (zero touch slop, instant response) on **`CUTOFF`**, **`RESONANCE`**, **`CHORUS`**, or **`REVERB`** on the Top Companion screen.
2. **Yellow FX Menu (All 9 Parameters):** Tap **Yellow** twice → use **D-Pad `◀/▶`** to pick from `CUTOFF`, `RESONANCE`, `CHORUS`, `DELAY`, `REVERB`, `FLANGER`, `TREMOLO`, `GLIDE`, `LFO RATE`, and **D-Pad `▲/▼`** to adjust value.

> [!TIP]
> **Layer Synth + Bass on ANY Instrument:** Open the **Gray** menu twice (`GRAY_SCALE_VOICE`) and press **D-Pad `▼`** until `BASS ON` appears — or simply tap the **`BASS`** pill inside the Top Companion's **Chord HUD**! This layers a `-1` octave root bass underneath any chord voice.

---

## 3. Custom Mode & 7×9 Edit Mode (63 Chord Slots)

| 7×9 Custom Edit Matrix | Custom Play Mode |
| :---: | :---: |
| ![Custom Edit Mode](screenshots/custom_edit_mode.png) | ![Custom Play Mode](screenshots/custom_play_mode.png) |

Standard diatonic scales restrict you to 7 chords in one key. **Custom Mode** unlocks **63 completely custom chord slots** (`7 pads × 9 Left Analog states`) so you can mix borrowed chords, secondary dominants, flats, and jazzy extensions on a single screen.

### Step-by-Step Setup
1. Tap **`EDIT CUSTOM`** in the bottom-right footer of the lower screen.
2. **Select a Pad (Row 1):** Tap any of the 7 pad slots (`L2+L1`, `L2+R1`, `R2`, `Y`, `B`, `A`, `X`).
3. **Select a Left Analog Position (Row 2):** Tap `• CTR` (stick released) or any of the 8 directions (`↑ ↓ ← → ↖ ↗ ↙ ↘`) — or simply **push your physical Left Analog Stick** in that direction to select it immediately!
4. **Pick a Root Note (Rows 3–4):** Organized cleanly across all 12 chromatic tones (`C`, `Db/C#`, `D`, `Eb`, `E`, `F`, `Gb/F#`, `G`, `Ab/G#`, `A`, `Bb`, `B`).
5. **Pick a Chord Quality (Rows 5–7):** Choose from **18 complete chord types**: `MAJ`, `MIN`, `DIM`, `AUG`, `SUS4`, `SUS2`, `MAJ7`, `MIN7`, `7TH`, `7SUS4`, `DIM7`, `M7B5`, `MAJ9`, `MIN9`, `9TH`, `ADD9`, `MADD9`, `6TH`.
6. Tap **`♪ PREVIEW`** to audition the voicing (every change also auto-previews and **auto-saves** immediately).
7. Tap **`✓ DONE • PLAY CUSTOM`** when ready to play!

### Live Performance Tip
- While holding any pad in **Custom Mode**, tilt the **Left Analog Stick** in any direction to morph into that pad's alternate chord slot **without releasing the pad**.
- Your **Beat Loop** keeps playing seamlessly when you enter `CUSTOM` mode!

---

## 4. 12 Drum Kits, 112 Beat Grooves & Left Analog Expansion

| Live Drums (`AFRO PERC`) | Beat Mode (`7 Pads`) | Beat Mode Top Companion |
| :---: | :---: | :---: |
| ![Afro Perc Drum Kit](screenshots/drums_afro_bottom.png) | ![Beat Mode Bottom](screenshots/beat_mode_bottom.png) | ![Beat Mode Top](screenshots/beat_mode_top.png) |

### Switching to `DRUMS` or `BEAT`
- Tap the **Red `MODE BPM`** button (or `L2 + A`) → use **D-Pad `◀` / `▶`** to select **`DRUMS`** (live 7-pad finger drumming) or **`BEAT`** (16-step groovebox).
- Adjust tempo with **D-Pad `▲` / `▼`** (`±1 BPM`, or hold **`L2 + D-Pad ▲/▼`** for `±5 BPM`) — or tap the **Red button 3 times** in rhythm for **Tap Tempo**!
- Close the Red menu by tapping the mini-OLED (or `Select`), then use **D-Pad `◀` / `▶`** to switch through all **12 Drum Kits** live.

### All 12 Stereo Drum Kits
| # | Kit Name | Sonic Character |
| :---: | :--- | :--- |
| `1` | **STUDIO LIVE** | Realistic acoustic punch kick, crisp snare wire, cross-stick, live toms & ride |
| `2` | **CLUB 909** | Classic Roland 909 house/club kick, snappy clap & bright metallic hats |
| `3` | **AFRO PERC** | Dundun bass, Djembe slap/tone, Shekere, Agogo bell, Talking drum & Clave |
| `4` | **AMAPIANO** | Deep South African Log Drum, tight shakers, snappy clap & airy tops |
| `5` | **TRAP 808** | Booming pitched 808 sub kick, crisp trap snare, rolls-ready hats & cowbell |
| `6` | **LATIN PERC** | Timbale, Cabasa, High Bongo, Conga slap & Latin Cowbell |
| `7` | **JAZZ BRUSH** | Feathered acoustic kick, swishing brush snare, foot hat, sizzle & jazz ride |
| `8` | **BOOM BAP** | Dusty, gritty golden-era hip-hop punch kick, crack snare & vinyl hats |
| `9` | **TECHNO IND** | Dark Berlin warehouse rumble kick, metallic industrial snare & 909 hats |
| `10` | **PHONK** | Hard-clipped 808 kick, distorted Memphis Phonk cowbell & crisp hats |
| `11` | **LINN 80S** | Vintage 1980s LinnDrum punch & gated snare feel |
| `12` | **DNB BREAK** | Tight, high-energy Drum & Bass breakbeat snare, punchy kick & fast ride |

### Left Analog Stick Expansion in `DRUMS` Mode (`21 Live Voices + 4 Auto-Rolls`)
| Left Stick Direction | Function |
| :--- | :--- |
| **`•` Center** | **Main 7 Kit Pads** (unique per kit!) |
| **`↑` Up** | **Bank B — Extra Percussion:** `SUB KICK`, `RIMSHOT`, `SHAKER`, `HI TOM`, `COWBELL`, `FLR TOM`, `CRASH` |
| **`←` Left** | **Bank C — Afro / World Perc:** `LOG LOW`, `DJMB SLP`, `SHEKERE`, `TALKING`, `AGOGO`, `LOG HIGH`, `CLAVE` |
| **`↖` Up-Left** | **High Pitch (`+5` semitones)** on Main Kit |
| **`↙` Down-Left** | **Low Pitch (`-5` semitones)** on Main Kit |
| **`↓` Down** | **Live `1/8` Note Auto-Roll** while holding any drum pad |
| **`→` Right** | **Live `1/16` Note Auto-Roll** while holding any drum pad |
| **`↗` Up-Right** | **Live `1/32` Note Auto-Roll** (trap snare/hat rolls!) |
| **`↘` Down-Right** | **Live `Triplet` Auto-Roll** |

### Left Analog Stick Expansion in `BEAT` Mode (`14 Styles × 8 Variations = 112 Grooves`)
- **Bank A (`•` Center + Tap Pads 1–7):** `ROCK` • `BREAK` • `DUB` • `FUNK` • `HOUSE` • `DEMBOW` • `SWING`
- **Bank B (Hold `←` or `→` + Tap Pads 1–7):** `AFROBEATS` • `AMAPIANO` • `TECHNO` • `TRAP` • `DNB` • `AFROHOUSE` • `PHONK`
- **Tap the active pad again** to stop the beat loop.
- **Flick `↑` / `↓`** (or **D-Pad `▲` / `▼`**) to step through **Variations `V1`–`V8`** (`V1` sparse → `V8` high-energy fill).
- **Hold `↗` (Up-Right):** Triggers an instant **Live Fill (`V8`)** as long as you hold it, dropping cleanly back on release!
- **Hold `↘` (Down-Right):** Triggers a **Live Breakdown** (temporarily mutes Kick & Snare for drop build-ups).

---

## 5. 6-Track Stereo Looper, 3-2-1 Count-In & Metronome

LowChord features a built-in **6-track stereo audio looper** (`CHORDS`, `BASS`, `LEAD`, `DRUMS`, `ARP/PAD`, `EXTRA`) visualized along the bottom of the Top Studio Companion.

### Recording Your First Loop
1. *(Optional)* Toggle the **Woodblock Metronome** with **`L2 + Start`** (or via Quick Settings → `METRONOME`).
2. Tap **`L3`** (Left Stick Click) — or tap the **mini-OLED** on Home:
   - On an empty loop, LowChord displays a full-screen tempo-synced **3 – 2 – 1 Count-In Overlay** with woodblock ticks and starts recording automatically on Beat 1!
3. Play your progression (chords, drums, bass, or melody).
4. Tap **`L3`** again at the end of your phrase to set the master loop length and enter **Playback**!

### Overdubbing, Tracks, Stopping & Clearing
- **Switch Active Track (`1`–`6`):** Tap any track lane directly on the Top Studio Companion, or open **Red Menu twice** (`RED_DRUM_LOOP`) → `LOOP TRACK` → D-Pad `▲/▼`.
- **Overdub:** Tap **`L3`** while playing to layer onto the currently selected track; tap **`L3`** again to finish the overdub.
- **Stop / Play Timeline:** Press **`Start`** (or **`L2 + B`**) to stop or restart loop playback at any time.
- **Mute / Clear Track / Clear All:** Tap **Red** twice (`RED_DRUM_LOOP`) → use **D-Pad `◀/▶`** to pick `MUTE TRK`, `CLEAR TRK`, or `CLEAR ALL` → press **D-Pad `▲`** (or `Start`).

---

## 6. USB-C MIDI Controller Setup (FL Studio 2025 / Serum 2 / Ableton)

Use LowChord as a portable hardware chord & expression controller for any desktop VST synthesizer!

### Step 1 — Enable Android USB MIDI Mode
1. Plug your Retroid Pocket Duo (or Android device) into your Windows/macOS PC using a **USB-C data cable** (not a charge-only cable).
2. Swipe down the Android notification panel and tap **Charging this device via USB / USB Preferences**.
3. Under **Use USB for**, select **`MIDI`**.
4. Open **LowChord** — verify the green **`MIDI CH1`** badge appears in the Top Companion header.

### Step 2 — Configure LowChord Audio & Channel
- **Hear only your PC VST (mute LowChord synth):** Press **Back** → toggle **`MIDI AUDIO`** to **`MIDI ONLY`** (or tap the green `MIDI CH1` pill on the Top Companion header).
- **Change MIDI Channel (`1–16`) or enable MIDI Clock Out:** Tap **Gray** 3 times (`GRAY_SYSTEM`) → navigate to `MIDI CH` or `MIDI CLK`.

### Step 3 — Connect to FL Studio 2025 & Serum 2
1. In **FL Studio 2025**, press **`F10`** (or go to **Options → MIDI Settings**).
2. Click **`Refresh device list`** at the bottom left.
3. In the **Input** list, click **`MIDI function`** (Windows default name for Android USB MIDI).
4. Set **Controller type** to **`(generic controller)`** and click **`Enable`** so the green light turns on.
5. Open your **Channel Rack**, load **Serum 2** (or any VST plugin), and click the green channel selection rectangle next to Serum 2.
6. Play any pad on LowChord — full chord voicings, inversions, Left Analog extensions, Right Analog Pitch Bend (`PB`), Mod Wheel (`CC 1`), Cutoff (`CC 74`), Resonance (`CC 71`), Reverb (`CC 91`), and Delay (`CC 94`) transmit directly to Serum 2!

> [!TIP]
> **Using Ableton Live / Logic Pro / Reaper:** Enable **Track** (and optionally **Remote** for CC knobs) next to `MIDI function` / `LowChord` in your DAW's MIDI Preferences, arm a MIDI track, and play!

---

## 7. Quick Settings Drawer, Themes, About Popup & Session Save/Load

| Quick Settings Drawer (`Back` Button) | About, Credits & Support Popup |
| :---: | :---: |
| ![Quick Settings Side Drawer](screenshots/quick_settings_drawer.png) | ![About LowChord Popup](screenshots/about_popup.png) |

Press **`Back`** (or tap **`SET`** on single-screen/phone layouts) to toggle the right-side **Quick Settings Drawer**:

| Setting | Options | Notes |
| :--- | :--- | :--- |
| **`FRAME RATE`** | `60 FPS` / `120 FPS` | Syncs both displays' refresh rate for 120Hz AMOLED responsiveness or longer battery life. |
| **`GRAPHICS`** | `QUALITY` / `PERF` | `PERF` simplifies glow shaders for extra battery savings. |
| **`THEME`** | `DARK` / `OLED BLK` / `CREAM` | Restyles both Top and Bottom screens simultaneously. |
| **`METRONOME`** | `ON` / `OFF` | Tempo-synced woodblock click (`Accent` on Beat 1). |
| **`UI SOUNDS`** | `ON` / `OFF` | Subtle HiChord-style navigation beeps (octave shifts stay silent for clean live playing). |
| **`MIDI AUDIO`** | `SYN+MIDI` / `MIDI ONLY` | `MIDI ONLY` mutes internal DSP audio while outputting USB MIDI. |
| **`SESSION SLOT`** | `◀ #1/10 ●/○ ▶` | Select any of **10 independent session slots (`#1`–`#10`)** using `◀`/`▶` arrows or D-Pad `◀`/`▶`. |
| **`SAVE SESSION`** | `SAVE #X` / `OVERWRITE #X` | Saves or overwrites the selected slot with your full studio snapshot (key, scale, octave, voice, FX, drum kit, beat, BPM, theme, and all 63 custom chords). |
| **`LOAD SESSION`** | `LOAD #X` / `EMPTY` | Restores the selected session slot instantly. |
| **`RESET SESSION`** | `DELETE #X` / `EMPTY` | Permanently deletes the selected session slot after a **warning confirmation popup** (`CANCEL` / `DELETE #X`). |
| **`RESET DEFAULT`** | `FACTORY` → `CONFIRM?` | Requires a second press within 3 seconds to prevent accidental wipes. |
| **`ABOUT`** | `INFO` | Opens the closable About popup with creator credits (**megaaziib / Romario Martinus**), Ko-fi, GitHub Sponsors, PayPal (`paypal.me/romramgames`), and `megaaziib@gmail.com`. |
| **`QUIT APP`** | `EXIT` | Cleanly stops audio, detaches secondary display, and closes LowChord. |

---

## 8. Play Modes & Right Analog Stick Modes Reference

### All 9 Play Modes (`Red Button → D-Pad ◀/▶`)
| Mode | Behavior |
| :--- | :--- |
| **`PLAY`** | Instant polyphonic block chords. |
| **`STRUM`** | Natural guitar-style upward chord roll across voices. |
| **`LEAD`** | Monophonic legato solo melody mode with smooth glide. |
| **`DRONE`** | Latched continuous chord sustain until you trigger a new chord or press **`Start`** to silence. |
| **`ARP`** | Tempo-synced arpeggiator (randomize arp pattern inside Red Menu 2 → `RAND ARP`). |
| **`REPEAT`** | Tempo-synced rhythmic chord re-triggering. |
| **`DRUMS`** | 7-pad live physical drum machine + Left Analog Banks B/C, Pitch & Auto-Rolls. |
| **`BEAT`** | 14-style × 8-variation groovebox + Left Analog Bank B, Live Fills & Breakdowns. |
| **`CUSTOM`** | Plays your 63-slot user-defined chord map (supports live Left Analog morphing). |

### All 4 Right Analog Stick Modes (Press `R3` to Cycle)
| Mode | X-Axis (Left / Right) | Y-Axis (Up / Down) |
| :--- | :--- | :--- |
| **`PITCH+MOD`** *(Default)* | Smooth Pitch Bend (`±2 st` default; configurable in Gray System Menu) | `↑` Vibrato / Mod Wheel (`CC 1`) • `↓` Low-pass Filter Dive |
| **`XY FILTER`** | Filter Cutoff Sweep | Filter Resonance Sweep |
| **`FX THROW`** | Stereo Delay Send | Lush Reverb Wash |
| **`PITCH+GLD`** | Smooth Pitch Bend | Portamento Glide / LFO Modulation Depth |

---

## 9. Troubleshooting & FAQ

- **No sound after waking my handheld from sleep?**
  LowChord includes an automatic sleep/wake audio stream watchdog that restarts the Oboe DSP stream upon screen wake. If audio is still muted, check your hardware volume rocker and verify **`MIDI AUDIO`** is set to **`SYN+MIDI`** (not `MIDI ONLY`) and **`MUTE`** is off in the Gray System Menu.
- **How do I play flat or sharp chords like `Ab`, `G#`, or `Bb`?**
  Either change your root key in the **Gray Menu** (`KEY / OCT` → D-Pad `◀/▶`), or tap **`EDIT CUSTOM`** to mix any flat/sharp roots (`Db/C#`, `Eb`, `Gb/F#`, `Ab/G#`, `Bb`) freely in **Custom Mode**!
- **How do I stop a latched `DRONE` chord?**
  Press **`Start`** (when no pad is held in `DRONE` mode) or switch to another play mode.
- **USB MIDI isn't showing up in FL Studio / Windows?**
  Confirm your USB-C cable supports **data** (many charging cables are power-only), switch Android's USB mode to **`MIDI`** *after* plugging in, then click **`Refresh device list`** inside FL Studio's MIDI Settings (`F10`).
- **How can I get access to the source code or report a bug?**
  LowChord is distributed as a pre-built APK via **[GitHub Releases](https://github.com/aziib/lowchord/releases)**. For source code inquiries, licensing, or support, email **megaaziib@gmail.com**.
