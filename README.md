<div align="center">

<img src="docs/screenshots/lowchord_icon.png" alt="LowChord App Icon" width="120" />

# LowChord

**Dual-Screen Pocket Chord Synthesizer, Drum Machine, 6-Track Looper & USB-C MIDI Controller for Android**

*Built for the Retroid Pocket Duo — adaptive across dual-screen handhelds, single-screen gaming handhelds, and Android smartphones.*

<p>
  <a href="https://github.com/aziib/lowchord/releases/latest">
    <img src="https://img.shields.io/badge/Download-LowChord%20v1.0.5%20APK-00D4FF?style=for-the-badge&logo=android&logoColor=white" alt="Download LowChord v1.0.5 APK" />
  </a>
  <a href="https://ko-fi.com/megaaziib">
    <img src="https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" />
  </a>
  <a href="https://paypal.me/romramgames">
    <img src="https://img.shields.io/badge/Donate-PayPal-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal" />
  </a>
  <a href="https://github.com/sponsors/aziib">
    <img src="https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" />
  </a>
  <a href="mailto:megaaziib@gmail.com">
    <img src="https://img.shields.io/badge/Source%20Code-Request%20Access-6C5CE7?style=for-the-badge&logo=gmail&logoColor=white" alt="Request Source Code Access" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Platform-Android%2012%2B%20(API%2031--36)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 12+" />
  <img src="https://img.shields.io/badge/Audio%20Engine-Native%20C%2B%2B20%20%2B%20Oboe-FF9F43?style=flat-square" alt="C++20 + Oboe Audio Engine" />
  <img src="https://img.shields.io/badge/Display-60Hz%20%2F%20120Hz%20AMOLED-3CE6FF?style=flat-square" alt="60Hz / 120Hz AMOLED" />
  <img src="https://img.shields.io/badge/Distribution-Prebuilt%20APK%20(Closed%20Source)-8B99B2?style=flat-square" alt="Closed Source APK" />
</p>

[Features](#-highlights--features) • [Screenshots](#-screenshots--themes) • [Supported Devices](#-supported-devices--adaptive-layouts) • [Installation](#-installation--setup) • [Controls](#-retroid-pocket-duo--gamepad-controls) • [Tutorials](#-quick-tutorials) • **[Full Wiki](https://github.com/aziib/lowchord/wiki)** • [Sponsor](#-support--sponsor)

</div>

---

> [!IMPORTANT]
> **Distribution & Source Code Policy:**
> **LowChord is a closed-source project** created by **megaaziib (Romario Martinus)**. Compiled **Android APK** builds are published on **[GitHub Releases](https://github.com/aziib/lowchord/releases/latest)** — the application source code is not publicly distributed in this repository.
>
> If you are interested in purchasing, licensing, or requesting access to the source code, please contact **megaaziib@gmail.com**.

---

## 🎹 What Is LowChord?

**LowChord** (`com.romram.lowchord`) turns dual-screen Android gaming handhelds — like the **Retroid Pocket Duo** — into an ultra-responsive, pocket-sized chord synthesizer, live groovebox, and hardware USB-C MIDI controller inspired by Pocket Audio's HiChord workflow.

Powered by a custom **native C++20 DSP engine on Google Oboe**, LowChord splits the instrument naturally across two displays:
- **Bottom 4.5" 4:3 Touchscreen:** 7 staggered, zero-latency multitouch chord/drum pads, a retro black mini-OLED menu display, and Gray / Yellow / Red hardware-style menu buttons.
- **Top 5.5" 16:9 Studio Companion:** Live oscilloscope, FFT spectrum analyzer, real-time Chord HUD & piano keyboard visualizer, snappy draggable DAW rotary knobs (`CUTOFF`, `RESONANCE`, `CHORUS`, `REVERB`), a 6-track stereo looper monitor, and a vertical Quick Settings Drawer.

---

## 📸 Screenshots & Themes

LowChord ships with **three synchronized themes** (**Midnight Dark**, **Pure Black OLED**, and **Classic Cream**) that restyle **both** the Top Companion and Bottom Keypad together.

### Midnight Dark *(Default)*
| Top Studio Companion (16:9) | Bottom Instrument Keypad (4:3) |
| :---: | :---: |
| ![Midnight Dark Top Companion](docs/screenshots/theme_dark_top.png) | ![Midnight Dark Bottom Keypad](docs/screenshots/theme_dark_bottom.png) |

### Pure Black OLED *(True `#000000` AMOLED)*
| Top Studio Companion (16:9) | Bottom Instrument Keypad (4:3) |
| :---: | :---: |
| ![Pure Black OLED Top Companion](docs/screenshots/theme_oled_top.png) | ![Pure Black OLED Bottom Keypad](docs/screenshots/theme_oled_bottom.png) |

### Classic Cream *(Pocket Hardware Inspired)*
| Top Studio Companion (16:9) | Bottom Instrument Keypad (4:3) |
| :---: | :---: |
| ![Classic Cream Top Companion](docs/screenshots/theme_cream_top.png) | ![Classic Cream Bottom Keypad](docs/screenshots/theme_cream_bottom.png) |

---

## ✨ Highlights & Features

- **50 Hand-Tuned Synthesizer Voices:**
  - **28 Classic Voices** (`01 Saw` through `28 Ocean`) spanning analog synths, acoustic & electric pianos, organs, strings, brass, guitars, woodwinds, vocals, FM bells, and ambient pads.
  - **6 Unison + Auto-Bass Presets** (`29 WaveSaw`, `30 SkyGlide`, `31 PulsePad`, plus `-1` octave matched-bass editions `32 NeonBass`, `33 TitanSky`, `34 GrooveSub`).
  - **8 Modern Bass Presets** (`35 RetroBass`, `36 CyberBass`, `37 DubWobble`, `38 FastWub16`, `39 GrowlBass`, `40 Acid303`, `41 ReeseDnB`, `42 Sub808Bss`).
  - **8 Realistic Acoustic, French-House, Ocarina & Color Bass Presets** (`43 RealPiano` no-legato grand, `44 RockGtr`, `45 AcousGtr`, `46 Violin`, `47 DaftSynth`, `48 Talkbox`, `49 Ocarina`, `50 ColorBass`).
- **9 Play Modes & 10 Musical Scales:** `PLAY`, `STRUM`, `LEAD` (monophonic legato), `DRONE`, `ARP` (tempo-synced), `REPEAT`, `DRUMS`, `BEAT`, and `CUSTOM` across 10 scales (`Major`, `Minor`, `Dorian`, `Mixolydian`, `Lydian`, `Harmonic Minor`, `Melodic Minor`, `Pentatonic`, `Blues`, `Phrygian`).
- **12 Physical Stereo Drum Kits × 21 Live Voices + Auto-Rolls:** From acoustic `STUDIO LIVE`, `CLUB 909`, and `JAZZ BRUSH` to `AFRO PERC`, `AMAPIANO`, `TRAP 808`, `LATIN PERC`, `BOOM BAP`, `TECHNO IND`, `PHONK`, `LINN 80S`, and `DNB BREAK` — expanded live with Left Analog Bank B, Bank C (Afro/World), pitch shift (`±5 st`), and tempo-synced `1/8`, `1/16`, `1/32`, and `Triplet` rolls.
- **112 Built-in Beat Grooves (`14 Styles × 8 Variations`):** Bank A (`ROCK`, `BREAK`, `DUB`, `FUNK`, `HOUSE`, `DEMBOW`, `SWING`) + Bank B (`AFROBEATS`, `AMAPIANO`, `TECHNO`, `TRAP`, `DNB`, `AFROHOUSE`, `PHONK`) with live Left-Analog fills (`↗`) and breakdowns (`↘`). Beats keep playing seamlessly when you switch into `CUSTOM` or any chord mode!
- **63-Slot Custom Chord Mode (`7 Pads × 9 Analog Positions`):** Map any pad and any Left Analog direction to any root (including flats/sharps like `Ab/G#`, `Bb`, `Eb`, `Db/C#`, `Gb/F#`) and any of **18 complete chord qualities** (`MAJ`, `MIN`, `DIM`, `AUG`, `SUS4`, `SUS2`, `MAJ7`, `MIN7`, `7TH`, `7SUS4`, `DIM7`, `M7B5`, `MAJ9`, `MIN9`, `9TH`, `ADD9`, `MADD9`, `6TH`), persisted automatically.
- **Live Chord Morphing & Expressive Sticks:** Move the Left Analog Stick while holding a note to morph chord qualities without releasing. Use the Right Analog Stick for smooth **Pitch Bend**, **Vibrato / Filter Dive**, **XY Filter**, **FX Throw**, or **Glide/LFO**.
- **6-Track Stereo Looper + 3-2-1 Count-In & Woodblock Metronome:** Layer chords, bass, lead, drums, arps, and extras directly in stereo with automatic tempo-synced 3-2-1 countdown.
- **Class-Compliant USB-C MIDI Controller:** Plug straight into Windows/macOS DAWs like **FL Studio 2025** (Serum 2, Vital, Omnisphere, Ableton Live, Logic Pro) with MIDI notes, Pitch Bend, Mod Wheel, CC Filter/FX, optional MIDI Clock Out, and `SYN+MIDI` / `MIDI ONLY` audio modes.
- **60Hz / 120Hz High-Refresh & Sleep-Safe Audio:** Runs silky-smooth at up to **120 FPS** on AMOLED displays, toggles between `QUALITY` and `PERF` rendering, automatically recovers audio cleanly after Android sleep/wake, and includes **Save Session / Load Session** presets.

---

## 📱 Supported Devices & Adaptive Layouts

LowChord automatically detects your display configuration and attached hardware controller at startup:

| Device Class | Examples | Automatic Layout Behavior |
| :--- | :--- | :--- |
| **Dual-Screen Handheld** | **Retroid Pocket Duo**, AYN Thor, Anbernic DDS, Anbernic RG DS | Top screen = Interactive Studio Companion, visualizers, draggable FX knobs, 6-track looper & right-side Settings Drawer. Bottom screen = 7-pad keypad + mini OLED. Both displays stay locked together so Back never closes one screen independently. |
| **Single-Screen Handheld** | Retroid Pocket Nova, Retroid Pocket 5, AYN Odin, Steam/Android handhelds | Companion screen turns off automatically; the 7-pad instrument keypad promotes to the primary display with the vertical Quick Settings Drawer accessible directly on screen. |
| **Android Smartphone (Touch-Only)** | Any Android 12+ phone without a connected gamepad | Promotes the instrument keypad to the primary screen and adds a **Virtual Left Analog Stick**, **Virtual Speaker** grille, and on-screen `OCT-` / `OCT+` & `SET` buttons. |

---

## 🚀 Installation & Setup

### 1. Download & Install the APK (`v1.0.5`)
1. Download **[LowChord-v1.0.5.apk](https://github.com/aziib/lowchord/releases/latest)** from **[GitHub Releases](https://github.com/aziib/lowchord/releases)**.
2. On your Android handheld or phone, allow installing APKs from your browser or file manager (**Settings → Apps → Special app access → Install unknown apps**).
3. Tap `LowChord-v1.0.5.apk` to install **LowChord** (`com.romram.lowchord`).
4. *(Optional — via ADB from PC):*
   ```bash
   adb install -r LowChord-v1.0.5.apk
   ```

### 2. First Launch on Dual-Screen Handhelds (Retroid Pocket Duo)
1. Ensure your handheld's secondary display is enabled in system settings before opening LowChord.
2. Launch **LowChord** — the Top Studio Companion opens on the 16:9 top display and the Interactive Keypad attaches automatically to the 4:3 bottom display.
3. Tap any chord pad (or press `Y`, `B`, `A`, `X`, `R2`) to play immediately!
4. Press the **Back** button at any time to toggle the right-side **Quick Settings Drawer** (`60/120 FPS`, `QUALITY/PERF`, `THEME`, `METRONOME`, `SAVE/LOAD SESSION`, `QUIT APP`).

> [!TIP]
> **Prevent Accidental Exit:** Pressing **Back** will **never** kick you out of LowChord or close one screen separately. It toggles the Quick Settings Drawer; choose **`QUIT APP`** inside the drawer whenever you want to exit cleanly.

---

## 🎮 Retroid Pocket Duo & Gamepad Controls

LowChord maps the 7 authentic staggered HiChord keys to comfortable thumb & trigger positions while keeping instant temporary octave shifts at your fingertips:

### Chord & Drum Pads
| Pad Position | Scale Degree | Physical Button | Touch |
| :--- | :--- | :--- | :--- |
| **Bottom 1** | `1` (`I` / Drum 1) | **`Y`** | Tap pad `I` |
| **Top Left** | `2` (`ii` / Drum 2) | **`L2 + L1`** | Tap pad `ii` |
| **Bottom 2** | `3` (`iii` / Drum 3) | **`B`** | Tap pad `iii` |
| **Top Center** | `4` (`IV` / Drum 4) | **`L2 + R1`** | Tap pad `IV` |
| **Bottom 3** | `5` (`V` / Drum 5) | **`A`** | Tap pad `V` |
| **Top Right** | `6` (`vi` / Drum 6) | **`R2`** | Tap pad `vi` |
| **Bottom 4** | `7` (`vii°` / Drum 7) | **`X`** | Tap pad `vii°` |

### Modifiers, Navigation & Shortcuts
| Control | Function |
| :--- | :--- |
| **Hold `L1`** | Temporary **`OCT -1`** while held *(range **`-3` to `+3`**; transposes held chords live!)* |
| **Hold `R1`** | Temporary **`OCT +1`** while held *(range **`-3` to `+3`**; transposes held chords live!)* |
| **Hold `L2`** | **Shift Modifier** (`L2+Y` Gray Menu, `L2+X` Yellow Menu, `L2+A` Red Menu, `L2+B` Looper Play/Stop, `L2+R2` Inversion, `L2+Start` Metronome, `L2+D-Pad ▲/▼` ±5 BPM) |
| **D-Pad** | On Home: `◀/▶` browse 42 instruments (or 12 drum kits in Drums/Beat), `▲/▼` shift base octave (or Beat Variations `V1–V8` in Beat mode). Inside Menus: navigate & adjust parameters (`±1 BPM` in Red Menu). |
| **Left Analog Stick** | **8-Way Chord Modifiers** (`↑` Flip Maj/Min, `↓` Sus4, `←` Dim7, `→` Maj7/m7, `↖` Aug, `↗` Dom7, `↙` 6/Sus2, `↘` 9th). Morphs chords live while held! Also switches Drum Banks/Rolls & Beat Banks/Fills. |
| **`L3` (Left Stick Click)** | **Looper Rec / Overdub** (with 3-2-1 count-in). Hold a pad + tilt Left Stick + click `L3` to **Chord Lock / Unlock** that pad! |
| **Right Analog Stick** | Expressive FX — **X:** Pitch Bend, **Y:** Vibrato (`↑`) / Filter Dive (`↓`). Press **`R3`** to cycle modes (`PITCH+MOD`, `XY FILTER`, `FX THROW`, `PITCH+GLD`). |
| **`Start`** | Looper Play/Stop (or stop Drone in `DRONE` mode; apply highlighted row inside Settings Drawer). |
| **`Select`** | Cycles `HOME → GRAY → YELLOW → RED → HOME`. |
| **`Back`** | Toggles the **Right-Side Vertical Quick Settings Drawer**. |

---

## 📖 Quick Tutorials

> Looking for the complete step-by-step setup & playing manual with all 42 instruments, 12 drum kits, 112 beat grooves, 6-track looper recipes, and DAW MIDI guides? Visit the **[LowChord GitHub Wiki](https://github.com/aziib/lowchord/wiki)** (or read **[`docs/TUTORIALS.md`](docs/TUTORIALS.md)**).

### 1. Browsing 50 Instruments & Sculpting FX
| Top Screen Sound Browser (`YELLOW MENU • SOUND (42)`) | Bottom Mini-OLED (`SOUND 40/42`) |
| :---: | :---: |
| ![Sound Browser Top](docs/screenshots/sound_browser_top.png) | ![Sound Browser Bottom](docs/screenshots/sound_browser_bottom.png) |

1. Tap the **Yellow `SOUND FX`** button (or press `L2 + X` / `Select` twice) to open the **Sound Browser**.
2. Use **D-Pad `◀` / `▶`** to step through all **50 instruments** (`01 Saw` → `50 ColorBass`), or press **D-Pad `▼`** to randomize patch + FX!
3. Press **D-Pad `▲`** (or tap **Yellow** again) to open the **9-parameter FX menu** (`CUTOFF`, `RESONANCE`, `CHORUS`, `DELAY`, `REVERB`, `FLANGER`, `TREMOLO`, `GLIDE`, `LFO RATE`).
4. **Quick Top-Screen Knobs:** Drag vertically on the four rotary knobs (`CUTOFF`, `RESONANCE`, `CHORUS`, `REVERB`) on the Top Studio Companion anytime for instant DAW-style tweaking — or tap `01 SAW`, `C MAJOR`, `PLAY • 120 BPM`, or `BASS` / `V.LEAD` / `INV` directly on the top header bar!

---

### 2. Custom Mode & 7×9 Edit Mode (63 Custom Chord Slots)
| 7×9 Custom Chord Editor | Custom Play Mode |
| :---: | :---: |
| ![Custom Edit Mode](docs/screenshots/custom_edit_mode.png) | ![Custom Play Mode](docs/screenshots/custom_play_mode.png) |

Need chords outside a single key (like `Abmaj9`, `Bb7`, `Gm`, `Cm7`, `Ddim`, `Abmaj7`)?
1. Tap **`EDIT CUSTOM`** in the bottom-right footer of the lower screen.
2. Pick one of the **7 pad slots** across the top row (`L2+L1`, `L2+R1`, `R2`, `Y`, `B`, `A`, `X`).
3. Pick one of the **9 Left Analog positions** right below (`• CTR` unpressed plus all 8 directions `↑ ↓ ← → ↖ ↗ ↙ ↘` — or simply tilt your physical Left Analog Stick to jump straight to that slot!).
4. Choose any **Root Note** (`C` through `B`, including organized flats/sharps like `Db/C#`, `Eb`, `Gb/F#`, `Ab/G#`, `Bb`) and any of **18 Chord Types** (`MAJ`, `MIN`, `DIM`, `AUG`, `SUS4`, `SUS2`, `MAJ7`, `MIN7`, `7TH`, `7SUS4`, `DIM7`, `M7B5`, `MAJ9`, `MIN9`, `9TH`, `ADD9`, `MADD9`, `6TH`). Every tap auto-saves and plays an instant preview!
5. Tap **`✓ DONE • PLAY CUSTOM`** to perform. Moving the Left Analog Stick while holding any pad smoothly morphs between your custom voicings without releasing!

---

### 3. Live Drum Kits & 112 Beat Loops (+ Left Analog Expansion)
| Live Drums (`AFRO PERC` Kit) | Beat Loops (`14 Styles × 8 Variations`) | Beat Mode Top Companion HUD |
| :---: | :---: | :---: |
| ![Afro Perc Drum Kit](docs/screenshots/drums_afro_bottom.png) | ![Beat Mode Bottom](docs/screenshots/beat_mode_bottom.png) | ![Beat Mode Top](docs/screenshots/beat_mode_top.png) |

- **Switch to `DRUMS` or `BEAT`:** Tap the **Red `MODE BPM`** button (or tap `PLAY • 120 BPM` on the Top Screen header) and use D-Pad `◀/▶` to pick `DRUMS` or `BEAT`.
- **Switch between 12 Drum Kits:** While on `DRUMS` or `BEAT` home, press **D-Pad `◀/▶`** (or tap `KIT: ...` on the Top Screen) to cycle all 12 kits (`STUDIO LIVE`, `CLUB 909`, `AFRO PERC`, `AMAPIANO`, `TRAP 808`, `LATIN PERC`, `JAZZ BRUSH`, `BOOM BAP`, `TECHNO IND`, `PHONK`, `LINN 80S`, `DNB BREAK`).
- **Left Analog Expansion in `DRUMS`:** Hold **`↑`** for **Bank B** (Extra Percussion), **`←`** for **Bank C** (Afro/World Percussion), **`↖`/`↙`** for High/Low Pitch (`±5 st`), or **`↓` / `→` / `↗` / `↘`** for live tempo-synced **Auto-Rolls** (`1/8`, `1/16`, `1/32`, `Triplet`).
- **Left Analog Expansion in `BEAT`:** Tap any pad to start/stop a Bank A groove (`ROCK`, `BREAK`, `DUB`, `FUNK`, `HOUSE`, `DEMBOW`, `SWING`). Hold Left Stick **`←` or `→`** and tap a pad for **Bank B** (`AFROBEATS`, `AMAPIANO`, `TECHNO`, `TRAP`, `DNB`, `AFROHOUSE`, `PHONK`). Flick **`↑`/`↓`** for Variations `V1–V8`, hold **`↗`** for a live **Fill**, or **`↘`** for a **Breakdown**.
- **Jam Chords Over Beats:** Leave a beat running and switch straight to **`PLAY`** or **`CUSTOM`** mode — the drum loop keeps grooving seamlessly underneath your chords!

---

### 4. Quick Settings Drawer, Themes, About Popup & Session Save/Load
| Quick Settings Drawer (`Back` Button) | About, Credits & Support Popup |
| :---: | :---: |
| ![Quick Settings Side Drawer](docs/screenshots/quick_settings_drawer.png) | ![About LowChord Popup](docs/screenshots/about_popup.png) |

Press the **`Back`** button anytime to slide open the vertical **Quick Settings Drawer** (navigate with D-Pad `▲/▼` and `A`/`Start`, or tap rows directly):
- **`FRAME RATE`:** Toggle **`60 FPS`** / **`120 FPS`** for 120Hz AMOLED displays.
- **`GRAPHICS`:** Toggle **`QUALITY`** (full glow & smooth curves) / **`PERF`** (battery-saving light render).
- **`THEME`:** Cycle **`DARK`** → **`OLED BLK`** → **`CREAM`** *(you can also tap the `LowChord` logo on either screen)*.
- **`METRONOME` / `UI SOUNDS` / `MIDI AUDIO`:** Toggle woodblock click, navigation beeps, and `SYN+MIDI` vs `MIDI ONLY`.
- **`SESSION SLOT (1–10)` / `SAVE SESSION` / `LOAD SESSION` / `RESET SESSION`:** Pick any of **10 independent session slots (`#1–#10`)** to save/overwrite, load, or delete (with a warning confirmation popup before deleting) your complete setup (instrument, FX, key, scale, BPM, drum kit, beat, theme, and all 63 custom chords).
- **`RESET DEFAULT` / `ABOUT` / `QUIT APP`:** Two-tap safety confirmation for factory reset, an **About & Support** popup (credits, donation links & source-code contact), and clean dual-screen app exit.

---

### 5. Using LowChord as a USB-C MIDI Controller (FL Studio 2025 / Serum 2)
1. Connect your handheld/phone to your PC or Mac with a **USB-C data cable**.
2. Swipe down the Android notification shade, tap **USB Preferences**, and set **Use USB for → `MIDI`**.
3. Open **LowChord** — a green **`MIDI CH1`** badge appears in the Top Studio Companion header! *(Open Quick Settings → set **`MIDI AUDIO`** to **`MIDI ONLY`** if you want to silence LowChord's internal synth and only hear your DAW VST.)*
4. In **FL Studio 2025**, open **Options → MIDI Settings (`F10`)**:
   - Click **Refresh device list**.
   - Under **Input**, select **`MIDI function`** (or your device's USB MIDI name), choose **`(generic controller)`**, and turn **`Enable`** ON.
5. In the **Channel Rack**, click **Serum 2** (or any VST instrument) so its green channel selection light is lit — every chord pad, Left Analog modifier, Right Analog Pitch Bend/Mod, and Octave shift on LowChord now plays your VST live!

See **[`docs/TUTORIALS.md`](docs/TUTORIALS.md#6-usb-c-midi-controller-setup-fl-studio-2025--serum-2--ableton)** for MIDI CC mappings, MIDI Clock Out, and troubleshooting.

---

## ☕ Support & Donate

Building LowChord — including its custom C++20 DSP synth & drum engine, dual-screen architecture, and multi-device handheld support — takes a lot of late nights, coffee, and hardware testing.

If you enjoy making music with LowChord and want to help fund future updates, instruments, drum kits, and APK releases, you can support the project via **Ko-fi**, **PayPal**, or **GitHub Sponsors**:

<div align="center">

<a href="https://ko-fi.com/megaaziib">
  <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Sponsor LowChord on Ko-fi" height="38" />
</a>
&nbsp;
<a href="https://paypal.me/romramgames">
  <img src="https://img.shields.io/badge/Donate%20via-PayPal-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal" height="38" />
</a>
&nbsp;
<a href="https://github.com/sponsors/aziib">
  <img src="https://img.shields.io/badge/Sponsor%20on-GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" height="38" />
</a>

- **Ko-fi:** [https://ko-fi.com/megaaziib](https://ko-fi.com/megaaziib)
- **PayPal:** [https://paypal.me/romramgames](https://paypal.me/romramgames)
- **GitHub Sponsors:** [https://github.com/sponsors/aziib](https://github.com/sponsors/aziib)

</div>

---

## 📬 Contact & Source Code Access

- **Author:** **megaaziib (Romario Martinus)**
- **APK Releases & Updates:** [https://github.com/aziib/lowchord/releases](https://github.com/aziib/lowchord/releases)
- **Purchase / Request Source Code Access:** **megaaziib@gmail.com**

---

<div align="center">
  <sub>Made with ❤️ for portable music makers • LowChord is an independent project and is not affiliated with Pocket Audio or Retroid.</sub>
</div>
