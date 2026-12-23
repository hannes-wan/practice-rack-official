# Practice Rack — Free Guitar Amp Sim, Cabinet IR Loader, Pedalboard & Looper

<div align="center">

<h3>Plug your guitar into an audio interface, tune up, dial in 5 free amp models and 7 cabinet IRs, and layer riffs on the phrase looper — standalone amp sim, VST3 & macOS AU.</h3>

![Community Edition — 15 Modules / 23 Rigs Free](https://img.shields.io/badge/Community_Edition-15%20Modules%20%E2%80%A2%2023%20Rigs%20Free-10b981?style=for-the-badge)
![Standalone + VST3 + macOS AU](https://img.shields.io/badge/Formats-Standalone%20%2B%20VST3%20%2B%20AU-8b5cf6?style=for-the-badge)
![5 Free / 8 Pro Amps + 7 Built-In Cab IRs](https://img.shields.io/badge/Tone-5%20Free%20Amps%20%2B%207%20Cab%20IRs-2563eb?style=for-the-badge)
![Built-In Chromatic Tuner + 45s Phrase Looper](https://img.shields.io/badge/Practice-Tuner%20%2B%2045s%20Looper-d97706?style=for-the-badge)
![Multi-Channel Pre-Routing Input Meters](https://img.shields.io/badge/Audio-Multi--Ch%20Hi--Z%20Meters-0f766e?style=for-the-badge)
![Native Rust DSP — Offline Desktop](https://img.shields.io/badge/Engine-Native%20Rust%20DSP%20%E2%80%A2%20Offline-475569?style=for-the-badge)

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/practice-rack/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/practice-rack/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/practice-rack/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/practice-rack/download/)

**[Download Community Edition](https://hannes-software.com/practice-rack/download/)** · [Watch demo](https://hannes-software.com/watch/practice-rack/) · **[Listen to Twin Clean & Brit Plexi Demos](https://hannes-software.com/practice-rack/#media-samples)** · **[BPM to ms Delay Calculator](https://hannes-software.com/tools/bpm-to-ms/)**

[Why Practice Rack](#why-practice-rack) · [Compare](#how-practice-rack-compares) · [Signal Flow](#explicit-guitar-signal-chain--looper-architecture) · [Pedal Order](#guitar-pedal-order--three-tone-recipes) · [Amps & Modules](#amps-cabinet-irs--complete-21-module-matrix) · [Looper](#post-fx-phrase-looper--stereo-wav-recorder) · [Editions](#community-edition-vs-optional-licensed-workflows) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![Practice Rack live guitar amp sim workbench showing the modular pedalboard, amp controls, tuner, and looper deck.](https://images.hannes-software.com/assets/practice-rack/screenshots/workbench-overview-53d8ad3054.webp)

<sub><strong>Practice Rack v0.1.18</strong> running <strong>5150 Modern Chug</strong> — Noise Gate, Compressor, Console Boost, Overdrive (<code>TS808 Tight</code>), and <code>5150 Lead</code> head beneath the live chromatic tuner (<code>A2</code>), tap tempo (<code>120 BPM</code>), and top-deck phrase looper.</sub>

</div>

---

> [!TIP]
> **Play your first riff in under 2 minutes:** Plug your guitar into a Hi-Z / Instrument input with wired headphones on the same interface, mute direct hardware monitoring (so you don’t hear a doubled dry string), pick **Twin Clean** + **Twin 2×12** (or switch straight to **Brit Plexi**), check tuning on the built-in chromatic tuner, and click the round looper ring on beat 1 to lay down a two-bar rhythm groove free in Community Edition.

---

## Why Practice Rack?

Guitarists searching for a **guitar amp sim**, **standalone amp sim**, or **free guitar amp plugins** usually have to pick between bloated studio suites that require launchers, cloud accounts, and DAW routing just to practice for fifteen minutes, or bare-bones freeware amp heads that lack a tuner, cabinet loader, modulation pedals, and phrase looper in one cohesive rack.

**Practice Rack** focuses every control around daily playing and honest tone shaping:

- **One-window daily practice — standalone app plus VST3 & macOS AU:** Launch standalone for zero-DAW practice with chromatic tuner, tap-tempo delay, and post-FX overdub looper — or insert the exact same DSP engine as a **VST3** (Windows, macOS, Linux) or **Audio Unit (AU)** (macOS) plugin on your DAW guitar tracks.
- **Explicit, reorderable guitar signal chain:** Drag modules anywhere in the chain and bypass stages without losing settings so you can hear immediately how drive, EQ, modulation, delay, and reverb behave before the preamp versus after the speaker cabinet.
- **Five free amp models & seven built-in cabinet IRs out of the box:** Audition **Twin Clean**, **Tweed Blues**, **Brit Plexi**, **5150 Lead**, and **Solo Liquid** across seven distinct speaker impulse responses (`V30 4×12`, `Greenback 4×12`, `Recto OS 4×12`, `British 2×12`, `Twin 2×12`, `Tweed 4×10`, `Doom 1×15`) before deciding whether you need custom WAV IRs or Pro modules.
- **Multi-channel interface discovery & pre-routing meters (v0.1.18):** See live input meters across inputs `1–2`, `3–4+` on PipeWire, PulseAudio, ALSA, CoreAudio, and Windows audio devices before routing — plus clean recovery if a USB cable is bumped or unplugged.
- **100% local real-time Rust DSP:** No cloud account, no background launcher, no marketplace upsell banners blocking your practice deck.

---

## How Practice Rack Compares

Different **guitar amp modeling software** suites optimize for different jobs — giant studio marketplaces, single-artist archetype bundles, open-source Linux racks, or fast standalone daily practice. Here is how **Practice Rack** compares:

| Software | Standalone + VST3 / AU | Free Starter Scope | Built-In Cab IRs + Custom WAV | Built-In Tuner & Looper | Linux Native | Account / Launcher |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Practice Rack** | ✅ Standalone + VST3 + AU | ✅ 15 Mods / 5 Amps / 23 Rigs | ✅ 7 Free / Custom WAV (Pro) | ✅ Free Tuner + 45s Looper | ✅ AppImage + VST3 | ✅ None (Community) |
| **AmpliTube 5 CS** | ✅ Standalone + Plugin | ⚠️ Limited Gear / Store UI | ✅ Built-In / Custom | ✅ Tuner / Looper | ❌ No | ❌ IK Product Manager |
| **Guitar Rig 7 Player** | ✅ Standalone + Plugin | ⚠️ Starter Rack | ✅ Built-In / IR Loader | ✅ Tuner / Loop Machine | ❌ No | ❌ Native Access |
| **Neural DSP Plugins** | ✅ Standalone + Plugin | ⚠️ 14-Day Trial Only | ✅ Per-Suite Cabs + IR | ✅ Tuner / Metronome | ❌ No | ❌ iLok Required |
| **TONEX CS** | ✅ Standalone + Plugin | ⚠️ Limited Tone Models | ✅ Built-In / Custom | ✅ Tuner Only | ❌ No | ❌ IK Product Manager |
| **Guitarix** | ⚠️ Linux Standalone / LV2 | ✅ Free Open Source | ✅ Convolver | ✅ Tuner Only | ✅ Linux Only | ✅ None |

**[Read our complete guitar amp sim & cabinet IR comparison guide →](https://hannes-software.com/practice-rack/help/compare-offline-guitar-amp-sims/)**

> [!NOTE]
> **Honest scope boundary:** Practice Rack’s serial module rack lets you place Delay and Reverb after the Cabinet IR in software — this is **software serial routing**, not a physical guitar amplifier’s hardware effects loop. When comparing any two amp models or speaker cabinets fairly, always feed **one identical dry DI guitar recording** into both rigs and **match output loudness** before judging tone. Need a dedicated bass amp and low-end rack? See **[Thump Forge](https://hannes-software.com/thump-forge/)**. Need guitar chord voicings and alternate-tuning charts? See **[Fretboard Lab](https://hannes-software.com/fretboard-lab/)**.

---

## Explicit Guitar Signal Chain & Looper Architecture

Every module processes your instrument input locally in order from left to right, feeding the permanent post-FX top-deck looper (and Pro stereo WAV recorder in standalone):

```text
   Guitar DI / Hi-Z In
            │
            ▼
   Input Meter + Tuner
   (Multi-Ch v0.1.18)
            │
            ▼
  Gate -> Comp -> Boost
     -> Drive (Pre-Amp)
            │
            ▼
   5 Free / 8 Pro Amps
            │
            ▼
   Cabinet IR Convolver
   (7 Built-In / Custom)
            │
            ▼
  EQ -> Exciter -> Mod
   -> Delay -> Reverb
       -> Limiter
            │
   ┌────────┴────────┐
   ▼                 ▼
Post-FX          Stereo WAV
Phrase Looper    Recorder
(45s / Undo)     (Pro)
```

---

## Guitar Pedal Order & Three Tone Recipes

Getting musical feel from **guitar amp and effects modeling software** comes down to **guitar pedal order** — especially which pedals hit the front of the amp versus which ones sit after the speaker cabinet.

![Practice Rack amp modeling section showing Classic Plexi Crunch gain, tone stack, and output controls.](https://images.hannes-software.com/assets/practice-rack/screenshots/neural-amp-edafdd2235.webp)

<sub><strong>Amp modeling stage</strong> running <strong>Classic Plexi Crunch</strong> — responsive gain staging, classic tone stack controls, and matched output trim.</sub>

### Standard Guitar Effects Chain Order Reference

| Position | Typical Modules | Why Placement Matters |
| --- | --- | --- |
| **1. Input & Dynamics (Pre-Amp)** | **Gate**, **Comp**, **Expander**, **Pitch** *(Pro)* | Cleans pickup hum and tracks clean single-note pitch before distortion adds harmonics |
| **2. Boost & Drive (Pre-Amp)** | **Console Boost**, **Drive** (e.g., `TS808 Tight`), **Capture** *(Pro)* | Pushes preamp headroom into tight saturation rather than simply raising post-cab loudness |
| **3. Amp & Speaker Cabinet** | **Amp Model** → **Cabinet IR** | Defines core breakup, midrange push, and speaker air; keep the cab fixed when comparing amps |
| **4. Sculpting & Motion (Post-Cab)** | **EQ**, **Exciter**, **Chorus**, **Phaser**, **Tremolo**, **Rotary** *(Pro)* | Shapes mix fit and stereo sweep cleanly without muddying gain stages |
| **5. Time, Space & Peaks (End)** | **Tap-Tempo Delay**, **Pattern Delay** *(Pro)*, **Reverb**, **Limiter** | Keeps echoes crisp over high-gain chords (place Delay **before** Amp only if you want gritty, blurred repeats) |

![Practice Rack Console Boost fader pushing headroom ahead of drive and amp in Liquid Solo Lead.](https://images.hannes-software.com/assets/practice-rack/screenshots/fader-boost-745f9656f0.webp)

<sub><strong>Console Boost before Drive & Amp</strong> in <strong>Liquid Solo Lead</strong> — long-throw boost fader with unity reference for deliberate preamp gain staging.</sub>

### Three Practical Signal Chains to Dial In Today

| Tone Goal | Amp + Cabinet IR | Chain Order & Settings | Listening Tip |
| --- | --- | --- | --- |
| **1. Clean Rhythm with Clear Attack** | **Twin Clean** + **Twin 2×12** | **Comp** (pre-amp) → Amp → Cab → subtle **Chorus** → light **Room Reverb** | Blend Comp so muted 16ths carry without squashing pick attack; bypass Chorus once to confirm low strings stay clear |
| **2. Tight Driven Crunch** | **Brit Plexi** or **5150 Lead** + **V30 4×12** | **Gate** → **Drive (`TS808 Tight`, low drive / high level)** → Amp → Cab | Raising Drive level into the amp tightens low-string breakup far differently than raising master volume |
| **3. Lead That Leaves Room** | **Solo Liquid** + **British 2×12** | **Boost** → Amp → Cab → **Exciter** → **Delay (`450 ms` dotted 8th @ `100 BPM`)** | Keep the first echo tucked under your main note and lower Feedback if repeats mask your next phrase (use [BPM to ms](https://hannes-software.com/tools/bpm-to-ms/) for other tempos) |

![Practice Rack Exciter stage adding upper harmonic sheen and pick clarity.](https://images.hannes-software.com/assets/practice-rack/screenshots/exciter-7e321a9b91.webp)

<sub><strong>Exciter module</strong> — adds controlled upper-harmonic presence so single-note melodies cut cleanly without pushing harsh treble or volume.</sub>

### Four Quick Order Experiments to Hear Immediately

- **Delay before vs. after Cabinet IR:** Play the built-in **Lead Solo** riff through **Brit Plexi** with Reverb off. After the cabinet, repeats echo cleanly; drag Delay in front of the amp and hear echoes collide inside the gain stage.
- **EQ before Drive vs. post-Cab:** Cutting low mud before Drive changes which frequencies clip; cutting after Cabinet IR shapes final room/mix balance.
- **Tremolo before vs. after Delay:** Before Delay produces echoing pulses; after Delay modulates both dry guitar and repeats together.
- **Limiter at the end:** Catches stray dynamic spikes; if it is constantly working, back off earlier stage levels instead.

![Practice Rack modular chain browser beside Delay and Reverb controls in Ambient Shimmer Wash.](https://images.hannes-software.com/assets/practice-rack/screenshots/signal-chain-session-248ceecda9.webp)

<sub><strong>Ambient Shimmer Wash</strong> — full module rack browser alongside tempo-synced Delay and atmospheric Reverb controls.</sub>

[Read the complete guitar pedal order & effects chain guide →](https://hannes-software.com/practice-rack/help/effects-reference/)

---

## Amps, Cabinet IRs & Complete 21-Module Matrix

### Eight Amp Models & Seven Built-In Cabinet IRs

| Category | Included Free in Community Edition | Unlocked in Professional & Team |
| --- | --- | --- |
| **Amp Models** | **5 Amps:** `Twin Clean`, `Tweed Blues`, `Brit Plexi`, `5150 Lead`, `Solo Liquid` | **+3 Amps (8 total):** `Modern Djent`, `Recto Heavy`, `Acoustic Air` |
| **Built-In Cabinet IRs** | **All 7 Cabinets:** `V30 4×12`, `Greenback 4×12`, `Recto OS 4×12`, `British 2×12`, `Twin 2×12`, `Tweed 4×10`, `Doom 1×15` | Same 7 built-in cabinets + **Custom WAV IR Loader** (mono conversion, sample-rate matched, normalized, up to **8,192 frames** / ~`171 ms` at `48 kHz`) |

![Practice Rack convolution Cabinet IR loader for built-in and custom WAV speaker impulses.](https://images.hannes-software.com/assets/practice-rack/screenshots/cabinet-ir-e9988eb81c.webp)

<sub><strong>Cabinet IR convolution loader</strong> — switch cleanly across all 7 built-in speaker cabinets in Community Edition, or load third-party mono/stereo WAV speaker impulses in Pro / Team.</sub>

### Complete 21-Module Breakdown (15 Free + 6 Pro)

| Signal Stage | 15 Free Community Modules | 6 Pro Modules (21 Total) |
| --- | --- | --- |
| **Input & Dynamics** | `Gate`, `Comp`, `Expander` | `Dynamic EQ` |
| **Pitch & Gain** | `Boost`, `Drive`, `Amp` | `Pitch`, `Capture` |
| **Tone & Speaker** | `EQ`, `Cabinet IR`, `Exciter` | *(Custom WAV IRs + 3 extra amps)* |
| **Modulation** | `Chorus`, `Phaser`, `Tremolo` | `Rotary`, `Harmonic Tremolo` |
| **Time, Space & Output** | `Delay`, `Reverb`, `Limiter` | `Pattern Delay` *(plus `Reverb Freeze`)* |

---

## Post-FX Phrase Looper & Stereo WAV Recorder

The standalone top deck puts a **free post-FX phrase looper** right beside the chromatic tuner — because it captures your processed guitar tone, you can lay down a clean **Twin Clean** rhythm pass and immediately switch to **Solo Liquid** to solo over it!

![Practice Rack built-in guitar phrase looper and stereo WAV take recorder.](https://images.hannes-software.com/assets/practice-rack/screenshots/looper-recorder-bc8f654dd0.webp)

<sub><strong>Top-deck looper & stereo WAV recorder</strong> — record up to 45 seconds at 44.1/48 kHz, stack overdubs with one-click undo, and capture finished stereo WAV takes in Pro / Team.</sub>

### Looper Deck State & Button Reference

| Current Looper State | Clicking the Round Ring | Clicking the Adjacent Text Button |
| --- | --- | --- |
| **`Empty`** | Starts recording pass 1 | Starts recording pass 1 |
| **`Rec`** | Closes the loop & starts playback immediately | Closes the loop & starts playback immediately |
| **`Play`** | Arms **Overdub (`Dub`)** on top of the loop | Stops playback & resets playhead to beat 1 |
| **`Dub`** | Finishes overdub & continues playing | Stops playback |
| **`Stop`** | Starts a new overdub | **Plays existing loop cleanly** *(use this to audition without recording string noise!)* |

- **Two-bar E minor practice drill:** Count 4 beats at `80 BPM` (a 2-bar loop in 4/4 takes `6.0 s` — rehearse with our **[Online Metronome](https://hannes-software.com/tools/online-metronome/)**), click the ring on beat 1 (`Em` bar 1 → `C` bar 2), and click again right on the next beat 1 without re-strumming. Use the **curved arrow** to undo the latest overdub, or **`×`** to clear the loop completely.
- **Buffer capacity:** Up to **`45 seconds`** at `44.1` or `48 kHz` (~`22.5 seconds` at `96 kHz` — at `60 BPM`, 4 bars = `16 s` and 8 bars = `32 s`).
- **Saving takes as stereo WAV (Pro / Team):** Start loop playback (or live playing), engage the separate **WAV Recorder**, let at least one full pass finish, and stop — files save as `practice-take-….wav` inside `Hannes Software/Practice Rack/recordings` under your user data folder.

[Read the quickstart & audio buffer guide →](https://hannes-software.com/practice-rack/help/quickstart/) · [Read the full phrase looper walkthrough →](https://hannes-software.com/practice-rack/help/looper/)

---

## Community Edition vs. Optional Licensed Workflows

**Practice Rack Community Edition is free to download and use.** Community Edition includes 15 guitar modules, 23 factory rigs, five amp models, seven built-in cabinet IRs, a chromatic tuner, and a phrase looper across standalone, VST3, and macOS AU. Pro unlocks all 21 modules and 48 factory rigs, stereo WAV recording, custom rig management, and custom WAV cabinet IR loading.

| Capability | Free Community Edition | Optional Licensed (Professional / Team) |
| --- | :---: | :---: |
| Standalone app + **`VST3`** (Win/macOS/Linux) + **`AU`** (macOS) *(direct installers)* | ✅ Included | ✅ Included |
| Amp models & built-in cabinet IRs | **5 amps** · **7 built-in IRs** | **8 amps** · **7 built-in IRs** + **Custom WAV IR loader** |
| Reorderable guitar effect modules | **15 modules** | All **21 modules** + **Reverb Freeze** |
| Factory rigs & custom rig management | **23 factory rigs** | **48 factory rigs** + save / import / export custom rigs |
| Chromatic tuner, tap tempo & post-FX overdub phrase looper | ✅ Included | ✅ Included |
| Separate **stereo WAV take recorder** | — | ✅ Unlocked |

> [!NOTE]
> **Local real-time audio vs. license checks:** All guitar DSP, cabinet convolution, tuning, looping, and DAW plugin processing run **100% locally on your computer** with zero cloud audio uploads. Community Edition needs no account or internet connection. Optional Website Direct licenses (`Professional` 1 device / `Team` 3 devices) require an internet connection for initial activation and periodic verification. [Compare desktop editions on hannes-software.com →](https://hannes-software.com/practice-rack/license/)

---

<div id="downloads"></div>

## Download Practice Rack 0.1.20

Practice Rack Community Edition is free to download and use.

- **Linux x64 (AppImage)** [practice-rack-0.1.20-linux-x64.AppImage](https://github.com/hannes-wan/practice-rack-official/releases/download/v0.1.20/practice-rack-0.1.20-linux-x64.AppImage) · 35.5 MiB
- **macOS universal** [practice-rack-0.1.20-macos-universal.dmg](https://github.com/hannes-wan/practice-rack-official/releases/download/v0.1.20/practice-rack-0.1.20-macos-universal.dmg) · 70.3 MiB
- **Windows x64** [practice-rack-0.1.20-windows-x64-setup.exe](https://github.com/hannes-wan/practice-rack-official/releases/download/v0.1.20/practice-rack-0.1.20-windows-x64-setup.exe) · 42.7 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/practice-rack/download/)

<details>
<summary><strong>Platform Installation, VST3 / AU Plugin Paths & SHA-256 Verification (Click to Expand)</strong></summary>

<br>

Every official release ships with a verified [`SHA256SUMS`](SHA256SUMS) manifest so you can check your installer before running it:

- **Windows (`x64` `.exe`):** Direct NSIS installer (`Windows 10` / `Windows 11`) bundling standalone Practice Rack and `PracticeRack.vst3` (`%LOCALAPPDATA%\Programs\Common\VST3`). Also published separately on the Microsoft Store (standalone app). Verify via PowerShell:
  `Get-FileHash .\practice-rack-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Apple Silicon & Intel):** Developer ID signed and notarized DMG bundling standalone Practice Rack, `PracticeRack.vst3` (`/Library/Audio/Plug-Ins/VST3`), and `PracticeRack.component` AU (`/Library/Audio/Plug-Ins/Components`). Verify via Terminal:
  `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage`):** Portable bundle (`glibc 2.35+`, PipeWire / PulseAudio / ALSA) with multi-channel pre-routing meters and bundled native `PracticeRack.vst3` (`usr/lib/vst3/` → `~/.vst3/`). Verify and run via Terminal:
  `sha256sum -c SHA256SUMS --ignore-missing && chmod +x practice-rack-*.AppImage && ./practice-rack-*.AppImage`

</details>

---

## Troubleshooting, Architecture & Privacy

<details>
<summary><strong>Troubleshooting Matrix — Hi-Z Input, Double Monitoring, Buffers & Tone (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **No guitar input signal on meters** | Guitar volume knob, Hi-Z jack, OS microphone permission | Pick your audio interface’s **Instrument / Hi-Z** input (not laptop mic), check the hardware interface LED, and grant OS mic/input permission if prompted. |
| **Input meters move, but headphones are silent** | Audio output device & interface mix knob | Select the same audio interface for output, verify headphones are plugged into the interface, and test system audio through it. |
| **Guitar sounds thin, phasey, or doubled** | Hardware direct monitoring enabled on interface | Mute **Direct Monitor** (or turn the Mix knob fully to Playback/USB) on your audio interface so you hear only the processed rack signal. |
| **Noticeable lag or audio crackles during chords** | Bluetooth output or audio buffer size | Switch to wired headphones on your interface, start at **`256 frames` @ `48 kHz`**, drop to **`128 frames`** (~`2.7 ms` per buffer) if stable, and step back up one notch if clicks appear. |
| **Distorted amp sounds overly dark or muffled** | Double speaker cabinet filtering | Bypass **Cabinet IR** once — if your input already passed through a mic’d speaker or hardware cab sim, double-convolving cuts top end. |
| **Loop repeats drift off tempo over 5 bars** | Loop closure timing (not amp lag) | Test one muted pick attack with the looper stopped first; if live feel is tight, clear the loop and close the ring exactly on the next beat 1 downbeat. |
| **Linux AppImage won’t open on double-click** | Execute permission or missing `libfuse2` | Run `chmod +x practice-rack-*.AppImage && ./practice-rack-*.AppImage`, or launch with `--appimage-extract-and-run`. |

</details>

<details>
<summary><strong>Under the Hood — Native Rust Real-Time DSP, Convolution & Privacy (Click to Expand)</strong></summary>

<br>

- **Unified standalone + plugin engine:** Standalone Practice Rack, `PracticeRack.vst3`, and macOS `PracticeRack.component` share one native Rust (`egui`) codebase, one deterministic 21-module DSP chain with 4× oversampled amp modeling, convolution cabinet IR processing, and identical preset serialization.
- **Transparent interface diagnostics (v0.1.18):** Multi-channel audio interface discovery exposes pre-routing input meters (including channels `3–4+`) across PipeWire, PulseAudio, ALSA, CoreAudio, and Windows drivers, with clean stream recovery on hot-unplug.
- **100% local & privacy-first:** Your dry guitar DI, custom WAV impulse responses, custom rigs, and recorded takes stay strictly on your disk — zero cloud uploads and zero launcher bloat.
- **Third-party notices:** Complete credits and notices ship inside every installer and in [LICENSE.md](LICENSE.md).

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. What is included in Practice Rack’s free guitar amp sim?</strong></summary>

<br>

**Practice Rack Community Edition is free to download and use** and gives you **15 guitar modules**, **23 factory rigs**, **5 amp models** (`Twin Clean`, `Tweed Blues`, `Brit Plexi`, `5150 Lead`, `Solo Liquid`), **all 7 built-in cabinet IRs**, a chromatic tuner, tap-tempo delay, and the 45-second overdub phrase looper — across standalone plus direct-installer **VST3** and **macOS AU** plugins, with no account required.

</details>

<details open>
<summary><strong>2. What is the best guitar pedal order for clean chords, crunch riffs, and lead solos?</strong></summary>

<br>

Start with **Gate / Comp → Boost / Drive → Amp → Cabinet IR → EQ / Modulation → Delay → Reverb → Limiter**. Putting Drive ahead of the Amp pushes natural breakup, while putting Delay and Reverb after the Cabinet IR keeps echoes crisp over distorted chords. Move Delay **before** the Amp only when you want dirty, blurred repeats inside the distortion stage. See our **[guitar pedal order reference](https://hannes-software.com/practice-rack/help/effects-reference/)**.

</details>

<details open>
<summary><strong>3. Which free guitar amp plugins come inside the desktop installer?</strong></summary>

<br>

The direct desktop installers bundle the standalone app alongside native **`VST3`** (`Windows`, `macOS`, `Linux`) and **`Audio Unit (AU)`** (`macOS`). Both plugin formats expose the same five free amps, seven built-in cabinets, 15 modules, and 23 factory presets as standalone Community Edition (and unlock the full 21 modules, 48 rigs, and custom WAV IRs with Pro or Team).

</details>

<details>
<summary><strong>4. How should I compare two guitar amp sims or cabinet IRs fairly?</strong></summary>

<br>

Record one clean **dry DI guitar track** in your DAW containing an open chord, a palm-muted riff, and a sustained high note, then insert Practice Rack on that channel. Hold the Cabinet IR constant while swapping amps to judge gain feel, or hold the Amp constant while swapping Cabinet IRs to judge speaker voicing — and always match output loudness before deciding.

</details>

<details>
<summary><strong>5. Can I load third-party WAV cabinet impulse responses?</strong></summary>

<br>

Yes — with **Professional** or **Team**, select **Custom WAV** inside the **Cabinet IR** module and open any speaker impulse WAV file. Practice Rack converts impulses to mono, resamples to your session rate, normalizes level, and supports up to **8,192 frames** (~`171 ms` at `48 kHz`).

</details>

<details>
<summary><strong>6. What audio buffer size should I use for responsive guitar monitoring?</strong></summary>

<br>

Connect wired headphones directly to your audio interface (avoid Bluetooth A2DP, which adds heavy codec lag), start at **`256 frames`** at `48 kHz`, and lower to **`128 frames`** (~`2.7 ms` per buffer) if playback stays click-free on full strummed chords. Remember to mute direct hardware monitoring on your interface so you don’t hear dry strings doubled over your amp tone.

</details>

<details>
<summary><strong>7. How does Practice Rack compare to AmpliTube, Guitar Rig, TONEX, or Neural DSP?</strong></summary>

<br>

Large studio suites often rely on account managers, iLok dongles, or trial timers and skip native Linux entirely. Practice Rack runs offline across Windows, macOS, and Linux with zero account friction, gives you 5 complete free amps, 7 built-in cab IRs, 15 modules, tuner, and post-FX looper in Community Edition, and opens fast enough for everyday 10-minute practice sessions.

</details>

<details>
<summary><strong>8. Can I record my guitar loops or riffs as stereo WAV files?</strong></summary>

<br>

The post-FX phrase looper (up to `45 s` at `44.1`/`48 kHz` with overdub undo) is free in Community Edition for daily practice. Saving finished performances via the separate **stereo WAV take recorder** (`practice-take-….wav`), saving/importing/exporting custom rigs, loading custom WAV IRs, and unlocking all 21 modules / 48 rigs are included in **Professional** and **Team**.

</details>

<details>
<summary><strong>9. Can I plug in a bass guitar, or is there a dedicated bass amp sim?</strong></summary>

<br>

You can plug any standard instrument into Practice Rack via an audio interface (and even try the built-in `Doom 1×15` cabinet), though Practice Rack is voiced primarily for electric guitar. For dedicated bass amp heads, crossover bi-amp drive, and bass speaker cabinets, check out **[Thump Forge](https://hannes-software.com/thump-forge/)**.

</details>

<details>
<summary><strong>10. Does Practice Rack run natively on Linux with PipeWire and multi-channel interfaces?</strong></summary>

<br>

Yes. Version `0.1.18` ships as a native Linux x64 AppImage + Linux `VST3` plugin with direct PipeWire, PulseAudio, and ALSA support, multi-channel interface discovery (including channels `3–4+`), live pre-routing input meters, and clean unplug recovery.

</details>

<details>
<summary><strong>11. Are there free browser guitar tools I can use alongside Practice Rack?</strong></summary>

<br>

Yes — use our zero-login browser utilities anytime: **[BPM to ms Delay Calculator](https://hannes-software.com/tools/bpm-to-ms/)**, **[Online Guitar Tuner](https://hannes-software.com/tools/guitar-tuner/)**, **[Online Metronome](https://hannes-software.com/tools/online-metronome/)**, **[Guitar Chord Finder](https://hannes-software.com/tools/guitar-chord-finder/)**, and **[Guitar Scale Finder](https://hannes-software.com/tools/guitar-scale-finder/)**.

</details>

---

## Explore More Offline Music Apps & Free Web Tools

Every app in the Hannes Software suite runs **100% locally** on Windows, macOS, and Linux with zero subscription lock-in:

| Tool | What It Does | Link |
| --- | --- | --- |
| **Thump Forge** | Dedicated offline bass amp sim, cabinet IRs & low-end rack (Standalone/VST3/AU) | [hannes-software.com/thump-forge/](https://hannes-software.com/thump-forge/) |
| **Fretboard Lab** | Guitar chord voicing workbench, DADGAD & alternate-tuning chart maker | [hannes-software.com/fretboard-lab/](https://hannes-software.com/fretboard-lab/) |
| **Session Craft** | Local 6-stem audio splitter, loop mixer & `SessionCraft.vst3` backing tracks | [hannes-software.com/session-craft/](https://hannes-software.com/session-craft/) |
| **Guitar Weave** | Chord-driven acoustic & electric rhythm guitar accompaniment plugin | [hannes-software.com/guitar-weave/](https://hannes-software.com/guitar-weave/) |
| **Type Pad** *(100% Free)* | 16-pad typing drum machine, step sequencer & DAW VST3/AU plugin | [hannes-software.com/type-pad/](https://hannes-software.com/type-pad/) |
| **Free Browser Guitar Tools** | [BPM to ms Calculator](https://hannes-software.com/tools/bpm-to-ms/) · [Guitar Tuner](https://hannes-software.com/tools/guitar-tuner/) · [Online Metronome](https://hannes-software.com/tools/online-metronome/) · [Guitar Chord Finder](https://hannes-software.com/tools/guitar-chord-finder/) · [Guitar Scale Finder](https://hannes-software.com/tools/guitar-scale-finder/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[Practice Rack help](https://hannes-software.com/practice-rack/help/) · [Report a bug](https://github.com/hannes-wan/practice-rack-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes Practice Rack installers here. The [software license](LICENSE.md) covers use and redistribution.
