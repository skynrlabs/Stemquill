# <img src="docs/icon-64.png" alt="" width="48" align="center"> Skynr MIDI

*Formerly **Stemquill**. Same app, new name: your settings carry over.*

[![License](https://img.shields.io/badge/license-Skynr_MIDI_License-blue?style=flat-square)](LICENSE)
[![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-%2410.99-0078D6?style=flat-square&logo=microsoft&logoColor=white)](https://apps.microsoft.com/search?query=Skynr%20MIDI)
[![skynrlabs.com](https://img.shields.io/badge/skynrlabs.com-%2410.99-18C6CC?style=flat-square)](https://skynrlabs.com/midi/)
[![Free demo](https://img.shields.io/badge/free_demo-Windows_%7C_Mac_%7C_Linux-2EA44F?style=flat-square)](https://skynrlabs.com/midi/)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6?style=flat-square)

> Turn audio stems into MIDI for any DAW.  
> Drums, bass, vocals, keys and synths, ready to play through your own instruments.

<p>
  <a href="https://apps.microsoft.com/search?query=Skynr%20MIDI"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>
</p>

$10.99 on the [Microsoft Store](https://apps.microsoft.com/search?query=Skynr%20MIDI): signed by Microsoft, installs in one click and updates itself. Prefer a regular installer, or on a Mac? Get it for the same $10.99 from [skynrlabs.com](https://skynrlabs.com/midi/) (Windows, Mac and Linux). Want both apps? [Skynr Master and Skynr MIDI together](https://itch.io/s/224163/skynr-labs-audio-toolkit-bundle-skynr-midi-skynr-master) are $17.99.

🎧 **Try it free first.** The free demo is on [skynrlabs.com](https://skynrlabs.com/midi/) for Windows, Mac and Linux, and as the free trial on the [Microsoft Store](https://apps.microsoft.com/search?query=Skynr%20MIDI). Converting, every setting and the preview work in full. Saved MIDI stops at 1:00, it converts up to 3 stems at a time, and the all-stems file is in the full version.

![Skynr MIDI screenshot](docs/screenshot.png)

**More:** [skynrlabs.com/midi](https://skynrlabs.com/midi/) &nbsp;·&nbsp; [Blog](https://skynrlabs.com/blog/) &nbsp;·&nbsp; [Support and FAQ](https://skynrlabs.com/support/) &nbsp;·&nbsp; [Contact](https://skynrlabs.com/contact/?app=midi)

---

## What Is Skynr MIDI?

Skynr MIDI is a desktop tool that listens to an audio stem and writes out what it hears as a MIDI file. Drop in a drum stem and you get kick, snare, hats, toms and cymbals on the right notes for your drum plugin. Drop in a bass or vocal stem and you get the melody line. Guitar, keys and synth stems come out as chords.

It's made with AI stems in mind: drop in a whole folder of Suno stems and each one gets the right type and a matching instrument sound, and slightly off-pitch AI vocals still come out as the notes that were sung.

Drag the `.mid` file into Waveform, FL Studio, Ableton, Reaper, Logic, Cubase or any other DAW, put your own instrument on it, and the part is yours to play, edit and rework.

---

## 💬 Why Skynr MIDI?

Stem separators are everywhere now, but a stem is still just audio. You can't swap the drum kit, fix one wrong note or change the groove. I wanted a simple way to get from "I have the stem" to "I have the part" so I could rebuild it with my own sounds in my own DAW.

Skynr MIDI is the bridge: audio in, MIDI out, with a preview so you can hear the result before you save it.

---

## ✨ Features

- 🥁 **Full drum kit detection**: kick, snare, closed and open hi-hat, high/mid/low toms, crash and ride; snares drenched in reverb are still snares, and a kick's beater click isn't mistaken for one
- 🎸 **Melodic stems**: bass and vocal lines as single notes, guitar, keys and synths as chords
- 🎤 **Natural vocals and bass**: corrects a voice that sits a little sharp or flat, holds notes through vibrato, and keeps slides as two notes instead of a run of short ones
- 🏷️ **Knows your stems**: Suno's stem names (Vocals, Backing Vocals, Drums, Percussion, Bass, Guitar, Keyboard, Strings, Brass, Woodwinds, Synth, FX) and producer names (808, Lead, Pluck...) pick the right type and a matching instrument sound in your DAW
- ⏱️ **Tempo detection**: measures the song's real BPM, to the hundredth, from the drums (or the bass), so the MIDI stays on your DAW grid to the last bar
- ▶️ **Preview before saving**: play any stem from its row with built-in sounds and watch its notes on a piano roll, with the original stem mixed in to check the timing; change a setting while it plays and you hear the new notes from the same spot
- 🎚️ **Humanize**: small timing and velocity changes so parts feel played, not programmed
- 🗺️ **Drum maps**: General MIDI (MT Power Drumkit, EZdrummer, Addictive Drums, Superior Drummer), pads in order (FL Studio FPC, Ableton Drum Rack, MPC) or your own custom notes
- 🎛️ **Per-stem settings**: sensitivity, humanize and drums for each stem, with Apply to all
- 📐 **Snap to grid**: keep the original feel or lock notes to 1/8, 1/16 or triplets
- 🎼 **Time signature**: 4/4, 3/4, 6/8, 7/8 and more, so the bar lines land in the right place in your DAW
- 🔑 **Key detection and snap to key**: finds the song's key and pulls stray out-of-key notes into it, which fixes many wrong notes in one go, while notes the song really plays (a borrowed chord, a blue note) stay as they are
- 🎹 **Chord names**: chord stems carry their chords (C, Am, G7...) as markers along your DAW's timeline
- 🗂️ **One file for the whole song**: every stem on its own named track, with its own instrument, in `<song> - all stems.mid`
- 🧠 **Remembers your settings**: the next Drums, Bass or Vocals stem you add starts with the settings you used last time
- 📦 **Drag and drop**: drop stems or a whole folder onto the window and convert them in one go
- ✅ **Always know where you stand**: each stem shows when it's saved, and says *changed · convert again* if you tweak it afterwards
- 🧭 **Everything on one page**: History, Settings and Help open as panels beside it, with keyboard shortcuts

---

## 📸 Screenshots

<table>
<tr><td width="50%"><img src="docs/shot-stems.png" alt="A whole folder of stems, each with its type"><br><sub>A whole folder of stems, each with its type</sub></td><td width="50%"><img src="docs/shot-vocal.png" alt="Vocals cleaned up into the notes that were sung"><br><sub>Vocals cleaned up into the notes that were sung</sub></td></tr>
<tr><td width="50%"><img src="docs/shot-chords.png" alt="Chords with names, ready for your DAW"><br><sub>Chords with names, ready for your DAW</sub></td><td width="50%"><img src="docs/shot-drum-maps.png" alt="Drum maps for your drum plugin"><br><sub>Drum maps for your drum plugin</sub></td></tr>
</table>

---

## 📥 Install

### Windows: Microsoft Store (recommended)

1. Open **[Skynr MIDI on the Microsoft Store](https://apps.microsoft.com/search?query=Skynr%20MIDI)** and buy it ($10.99 USD, or the local price where you are).
2. Open **Skynr MIDI** from the Start menu.

The Store version is signed by Microsoft, so there's no security warning, it includes better chord detection, and it **updates itself** automatically. Every update is free. To remove it, use **Settings → Apps → Skynr MIDI → Uninstall**.

### Windows: installer from skynrlabs.com

1. Download **`Skynr MIDI_x.y.z_x64-setup.exe`** from [skynrlabs.com](https://skynrlabs.com/midi/) ($10.99 USD; payment and downloads are handled by itch.io).
2. Run it and click through the installer. No admin rights needed.
3. Open **Skynr MIDI** from the Start menu (or the desktop shortcut, if you ticked it).

> Windows may show **"Windows protected your PC"** because this installer isn't code-signed. Click **More info → Run anyway**, or get the signed version from the [Microsoft Store](https://apps.microsoft.com/search?query=Skynr%20MIDI).

To update, run the newer installer. To remove, use **Settings → Apps → Skynr MIDI → Uninstall**.

### Mac: app from skynrlabs.com

1. Download the Mac app from [skynrlabs.com](https://skynrlabs.com/midi/) ($10.99 USD; payment and downloads are handled by itch.io). It's one universal app for Apple Silicon and Intel Macs.
2. Open the disk image (.dmg) and drag **Skynr MIDI** into your **Applications** folder.
3. Open **Skynr MIDI** from Applications.

The Mac app is signed and notarized by Apple, so it opens without a security warning. It needs macOS 11 (Big Sur) or newer, and chords come from basic-pitch on every Mac. To update, replace the old Skynr MIDI in Applications with the new one; your settings are kept.

### Linux

Download the `.deb` (Ubuntu, Debian, Mint and the like) or the `.AppImage` (any distribution) from [skynrlabs.com](https://skynrlabs.com/midi/). Install the `.deb` with your software installer or `sudo apt install ./skynr-midi_*.deb`; or make the AppImage executable (`chmod +x Skynr*MIDI*.AppImage`) and run it.

---

## ⚙️ How It Works

Everything happens on the **Convert** page, top to bottom:

1. **Drop your stems** (or a whole folder of them) onto the window, or click **Add stems...** (WAV, MP3, FLAC, AIFF, OGG or M4A). Each stem gets its own row. Its type is read from the file name (see [Stem names](#-stem-names)); change it in the row if needed.
2. **Song:** click **Detect** to measure the song's tempo (from the drums, or the bass if there are no drums) and find its key, or type the BPM. Tempo, **Snap to grid**, **Time signature** and **Key** are shared by every stem, because it's one song. Get the tempo right: it decides which beat each note lands on. Set **Key** to **Detected key** (or pick the key) to pull out-of-key notes into it; drums are never changed.
3. **Click a stem** to see its own settings on the right: **Sensitivity**, **Humanize** and, for drum stems, which drums to write and the drum map. **Apply to all stems** copies them to the rest.
4. Click **Play** on a stem's row to hear it with built-in sounds; the button turns into **Stop** while it plays, and the notes found show on the right (a piano roll, or one lane per drum, with the chord names along the top). Tick **Mix in the original** (on the Notes found card) to check the timing against the real audio. Change a setting while it plays and Skynr MIDI finds the notes again in the background and carries on from the same spot; the card shows *Updating…*, then *Updated*. While a stem plays, the other rows stay put so the settings on screen always match what you hear; press **Play** on another stem to switch to it.
5. Click **Convert … to MIDI** (it says how many stems). Each row shows when its file is saved as `<name> - <type>.mid`. Change a setting afterwards and the row says **changed · convert again**, so you never drag an out-of-date file into your DAW.

**History** lists everything Detect, Play and Convert did; **Show file** finds a saved file.

**Settings** holds where files are saved (next to each stem by default), whether the folder opens when converting finishes, whether to also save the whole song in one file and to write chord names, the drum note numbers (see [Drum Maps](#-drum-maps)), and **Reset everything to defaults** (which also forgets the settings remembered for each kind of stem).

Then set your DAW project to the same tempo and drag each `.mid` onto its instrument track at bar 1, or drag in `<song> - all stems.mid` to get every stem on its own track at once. The song name comes from what the stems' names have in common (`Midnight Drive (Vocals).wav`...) or else their folder.

| Stem type | What you get |
|---|---|
| `drums` | Drum hits on MIDI channel 10, mapped to your drum plugin |
| `bass` | The bass line as single notes |
| `vocal` | The lead vocal melody as single notes |
| `melodic` | Guitar, keys, fiddle and chords (several notes at once) |
| `synth` | Synths and pads (several notes at once) |

### 🏷️ Stem names

Skynr MIDI reads the stem's file name to pick its type and the instrument sound your DAW plays it with. The names cover Suno's stems and the usual names from other splitters:

| File name contains | Type | Sound in your DAW |
|---|---|---|
| Drums, Percussion | `drums` | Your drum plugin (channel 10) |
| Bass, 808 | `bass` | Fingered bass |
| Vocals, Vox, Voice | `vocal` | Choir |
| Backing Vocals, Harmony, Choir | `melodic` (harmonies are chords) | Choir |
| Synth, Pad | `synth` | Pad |
| Keyboard, Keys, Piano | `melodic` | Piano |
| Organ | `melodic` | Organ |
| Strings, Violin, Cello | `melodic` | Strings |
| Brass, Trumpet, Horn | `melodic` | Brass |
| Woodwinds, Flute, Clarinet | `melodic` | Flute |
| Sax | `melodic` | Sax |
| Guitar, or anything else | `melodic` | Guitar |
| Lead, Saw, Pluck, Seq, Stab, Bell (not Lead Vocals or Lead Guitar) | `synth` | Lead synth |
| FX | `synth` (with a note that sound effects rarely make useful MIDI) | Pad |

Change a stem's type by hand and it gets that type's usual sound.

### ⌨️ Keyboard shortcuts

| Keys | Action |
|---|---|
| `Ctrl+O` | Add stems |
| `Ctrl+T` | Detect tempo and key |
| `Space` or `Ctrl+P` | Play the selected stem |
| `↑` `↓` | Pick a stem |
| `Esc` | Close the open panel, or stop playback |
| `Ctrl+Enter` | Convert to MIDI |
| `Ctrl+2` to `Ctrl+4` | History, Settings, Help (again to close) |
| `F1` | Help |
| `Ctrl+Q` | Quit |

---

## 🥁 Drum Maps

| Drum | General MIDI | Pads in order |
|---|---|---|
| Kick | 36 | 36 |
| Snare | 38 | 37 |
| Closed hi-hat | 42 | 38 |
| Open hi-hat | 46 | 39 |
| Low tom | 43 | 40 |
| Mid tom | 45 | 41 |
| High tom | 48 | 42 |
| Crash | 49 | 43 |
| Ride | 51 | 44 |

**General MIDI** works with MT Power Drumkit 2, EZdrummer, Addictive Drums, Superior Drummer, Steven Slate Drums and most drum plugins. **Pads in order** is for pad samplers: load your sounds onto the pads in the order above. Choose **Custom** to type any note, and your map is remembered for next time.

Some DAWs name octaves differently, so the same kick note can show as C1 or C2. It's only a label; the note number is the same.

---

## 🎚️ Only Have the Full Song?

Skynr MIDI turns **stems** into MIDI: one instrument per file. If you only have the finished, mixed song, split it into stems first, then drop the stems into Skynr MIDI.

- **[Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui)**: free and open source, runs on your own computer (Windows, Mac and Linux).
- **[BandLab Splitter](https://www.bandlab.com)**: free, in your browser or the BandLab app.
- **[Moises](https://moises.ai)**: free plan with a monthly limit, on the web and mobile.
- **[LALAL.AI](https://www.lalal.ai)**: paid plans, with a free trial, on the web.
- **Your DAW may already have one:** Logic Pro, Ableton Live 12 Suite, FL Studio (Producer Edition and up) and Audacity (free, with its OpenVINO plugins) can all split songs into stems.

Split stems always carry a little of the other instruments, so expect a bit more cleanup than with the original stems. Drums, bass and vocals convert best; the "other" stem (keys, guitar and synths together) is the hardest. Skynr MIDI isn't connected to any of these tools.

## 💡 Tips

- Automatic transcription is a starting point, not a finished part. Expect to fix some notes, especially toms, ghost notes and busy strumming.
- Cleaner stems give better results. Bleed from other instruments means extra notes.
- AI-generated songs often play at a slightly different tempo than the prompt asked for. Use **Detect** rather than trusting the prompt.
- Crash and Ride start unticked because cymbals can bring back metallic sounds. Turn them on if your stem has clear cymbals.
- Side-stick, bell, china and left/right crash aren't detected, so add them by hand where you want them.
- The preview uses simple placeholder sounds. Your real drum kit or synth will sound much better.

---

## 🩺 Troubleshooting

| Problem | Fix |
|---|---|
| **"Windows protected your PC"** when installing | That's the installer from skynrlabs.com, which isn't code-signed. Click **More info → Run anyway**, or install the signed version from the [Microsoft Store](https://apps.microsoft.com/search?query=Skynr%20MIDI). |
| The Mac app won't open | Make sure you dragged it into **Applications** first and are on macOS 11 or newer. If it still won't start, tell us in [an issue](https://github.com/skynrlabs/SkynrMidi/issues). |
| Skynr MIDI won't open | End any **Skynr MIDI.exe** in Task Manager and try again. If it still won't start, tell us in [an issue](https://github.com/skynrlabs/SkynrMidi/issues). |
| MIDI drifts out of time in the DAW | The project tempo doesn't match. Click **Detect** and set your DAW to that exact BPM, decimals included (121.31, not 121). If it's half or double what you expect, use the number that matches the song's feel. |
| Too many junk notes | Click the stem and lower its **Sensitivity** (try 0.6); for drums, untick the drums you don't need. |
| Missing quiet notes | Click the stem and raise its **Sensitivity** (try 1.0). |
| Drums land on the wrong sounds | Pick the drum map that matches your plugin (in a drum stem's settings), or type your own note numbers on the **Settings** page. |
| No sound when previewing | Check the output device on the **Settings** page and your volume. If it can't play, the status line says why; the notes still show on the right. |

Still stuck? [Open an issue](https://github.com/skynrlabs/SkynrMidi/issues) with your settings and, if you can share it, a short clip of the stem.

---

## 🔐 Privacy

Skynr MIDI runs entirely on your computer. Your audio is never uploaded anywhere. Besides your MIDI files, it only writes a small `settings.json` with your settings in `%APPDATA%\Skynr MIDI` on Windows, `~/Library/Application Support/Skynr MIDI` on macOS or `~/.config/skynr-midi` on Linux, the window's size and position, and the preview's sounds in your own cache folder. Nothing is sent anywhere.

---

## 💚 Support Skynr MIDI

Skynr MIDI is made by one person. If it saves you time, you can buy it for $10.99 on the [Microsoft Store](https://apps.microsoft.com/search?query=Skynr%20MIDI) or at [skynrlabs.com](https://skynrlabs.com/midi/) (both apps together are $17.99 with the [bundle](https://itch.io/s/224163/skynr-labs-audio-toolkit-bundle-skynr-midi-skynr-master)), or sponsor Skynr Labs on [GitHub Sponsors](https://github.com/sponsors/skynrlabs). It keeps new features coming. A rating or review on the [Microsoft Store](https://apps.microsoft.com/search?query=Skynr%20MIDI), starring the repo, and sharing it with other producers all help too.

---

## 🐞 Bugs and ideas

Found a bug, a sound problem, or have an idea? [Open an issue](https://github.com/skynrlabs/SkynrMidi/issues/new/choose), or use the [contact form](https://skynrlabs.com/contact/?app=midi&kind=bug) on skynrlabs.com. This repo is where Skynr MIDI is released and supported; the source code itself is private.

## 🔒 Security

See [SECURITY.md](SECURITY.md) to report a vulnerability privately.

## 💬 Help

Questions about using it? See [Support and FAQ](https://skynrlabs.com/support/), send a message with the [contact form](https://skynrlabs.com/contact/?app=midi), or email [support@skynrlabs.com](mailto:support@skynrlabs.com).

## 📄 License

Skynr MIDI is proprietary software under the [Skynr MIDI License](LICENSE). Copyright © 2026 Skynr Labs.

- **You can** install and use Skynr MIDI on computers you own or control, whatever you paid for it.
- **The music is yours.** MIDI you make with Skynr MIDI is yours to use however you like, commercial releases included.
- **You can't** share, sell or reverse-engineer Skynr MIDI without written permission (except as the third-party libraries' own licenses allow). Point people to [skynrlabs.com](https://skynrlabs.com/midi/) or the [Microsoft Store](https://apps.microsoft.com/search?query=Skynr%20MIDI) instead.

Earlier versions released under the MIT License, and the source code once published under the earlier source-available Stemquill License, stay under those licenses. See [LICENSE](LICENSE) for the full terms.

### Third-party libraries

Skynr MIDI is built on [basic-pitch](https://github.com/spotify/basic-pitch) (Apache 2.0, including its trained model), [tract](https://github.com/sonos/tract) (Apache 2.0 / MIT), [Symphonia](https://github.com/pdeljanov/Symphonia) (MPL 2.0), [RustFFT](https://github.com/ejmahler/RustFFT) and [RealFFT](https://github.com/HEnquist/realfft) (MIT / Apache 2.0), [cpal](https://github.com/RustAudio/cpal) (Apache 2.0), [Tauri](https://tauri.app) (MIT / Apache 2.0), [Svelte](https://svelte.dev) (MIT) and the Roboto font (Apache 2.0), and the libraries they use.

---

Made by [Skynr Labs](https://skynrlabs.com) &nbsp;·&nbsp; [skynrlabs.com](https://skynrlabs.com/midi/) &nbsp;·&nbsp; [Microsoft Store](https://apps.microsoft.com/search?query=Skynr%20MIDI) &nbsp;·&nbsp; [GitHub Sponsors](https://github.com/sponsors/skynrlabs)
