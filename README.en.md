<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo/png/cuekoda-logo-sombre@2x.png">
    <img src="assets/logo/png/cuekoda-logo-clair@2x.png" alt="CueKoda — Analyze. Cue. Mix." width="520">
  </picture>
</p>

<p align="center">
  <b>Local audio analysis, track preparation and export to DJ software.</b><br>
  <a href="https://hadr1en.github.io/cuekoda/">Project website</a> · <a href="docs/MATRICE_EXPORT.md">Export reference (French)</a>
</p>

<p align="center">
  <a href="https://github.com/Hadr1en/cuekoda/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Hadr1en/cuekoda?label=download&color=8A6DFF"></a>
  <img alt="macOS and Windows" src="https://img.shields.io/badge/macOS%2013%2B%20%C2%B7%20Windows%2010%2F11-00D2DC">
  <a href="LICENSE"><img alt="License AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-blue"></a>
  <img alt="100% local" src="https://img.shields.io/badge/100%25-local-2ea44f">
  <a href="README.md"><img alt="Français" src="https://img.shields.io/badge/README-Fran%C3%A7ais-lightgrey"></a>
</p>

<p align="center">
  <img src="docs/screenshots/en/detail.png" alt="CueKoda: library, waveform with sections, energy curve and hot cues" width="100%">
</p>

CueKoda is a **track-preparation application for DJs** on macOS and Windows. It analyses audio locally, suggests editable cues and exports collections as **rekordbox XML** or **Traktor NML**.

## Contents
- [Principles](#principles)
- [Download and install](#download-and-install)
- [Get started in 4 steps](#get-started-in-4-steps)
- [Features in detail](#features-in-detail)
  - [Analysis](#1-analysis) · [Hot cues and memory cues](#2-hot-cues-and-memory-cues) ·
    [Structure and vocals](#3-structure-and-vocals) · [Loops](#4-loops) · [Mixing and transitions](#5-mixing-and-transitions) ·
    [Mix order](#6-suggested-mix-order) · [Library](#7-library) · [Export](#8-export-to-dj-software) ·
    [Settings, updates, language](#9-settings-updates-and-language)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Privacy and safety](#privacy-and-safety)
- [For developers](#for-developers)

## Principles
- **Editable suggestions.** Every suggestion shows its confidence (high / medium / low) and why
  it was made.
- **Persistent edits.** Re-analysis preserves manually edited cues, sections and vocal passages.
- **Local analysis.** Analysis is 100% local. Audio files are never uploaded, modified, moved
  or deleted.

## Download and install
Installers are rebuilt for every application change merged into `main` and published in the
[**Releases**](https://github.com/Hadr1en/cuekoda/releases/latest).

| System | File |
|---|---|
| macOS 13+ Apple Silicon (M1 to M4) | `CueKoda-<version>-mac-arm64.dmg` |
| macOS 13+ Intel | `CueKoda-<version>-mac-x64.dmg` |
| Windows 10 / 11 64-bit | `CueKoda-<version>-windows-setup.exe` |

**Intel Macs running macOS Monterey (12).** The Intel DMG requires macOS Ventura (13) or later.
CueKoda uses Electron 45, and [Electron requires macOS 13 starting with version 44](https://www.electronjs.org/blog/electron-44-0).
If your Mac can be upgraded, follow [Apple’s macOS upgrade guide](https://support.apple.com/en-us/102662),
then download the `-mac-x64.dmg` file from Releases. CueKoda currently offers no Monterey-compatible installer.

**First launch:** the app is not signed by Apple or Microsoft yet.
- **macOS**: drag CueKoda to Applications, open it once, then System Settings › Privacy & Security ›
  **Open Anyway**.
- **Windows**: at the SmartScreen warning, **More info** › **Run anyway**.

**Updates** — CueKoda checks public GitHub releases. Installers are also available from GitHub Releases for manual updates.

## Get started in 4 steps
1. **Import**: drop files or a folder onto the window, or use "+ Files" / "+ Folder". Formats: MP3, WAV,
   AIFF, FLAC, M4A / AAC, OGG, Opus, WMA.
2. **Analyse**: analysis starts on its own, several tracks at a time. Each row shows the current stage and
   percentage.
3. **Check and correct**: click a track, listen, drag cues on the waveform, fix BPM, grid or key if needed.
   The **Reliability** column indicates which tracks to review first.
4. **Export**: "Export…", select a format, save the file and follow the import instructions.

## Features in detail

### 1. Analysis
<img src="docs/screenshots/en/progress.png" alt="Analysis progress: stage and percentage per track, place in the queue" width="100%">

| Data | What CueKoda does |
|---|---|
| **BPM** | Estimate, half / double time chosen from the audio, stability, confidence. Manual correction, ÷2 and ×2. |
| **Beatgrid and downbeat** | Phase locked to about 2 ms on the attacks. The downbeat is voted from section changes and from **kick / bass entries**, and marked "uncertain" when the vote is close. Corrections: "Downbeat here", ±10 ms, +1 beat. |
| **Variable tempo** | Detects tempo changes and builds a tempo map (one marker per range), exported to rekordbox. |
| **Key** | Musical notation, **Camelot** and Open Key. A second pass flags ambiguous keys and lists alternatives. Detected key changes appear in Info. |
| **Loudness** | Integrated LUFS, loudness range, true peak, RMS, peak (ffmpeg `ebur128`). |
| **Energy** | 1–10 score and a per-bar curve (loudness normalised by integrated LUFS, attack density, low end, brightness). |
| **Structure** | Intro, build-up, drop, breakdown, outro, 8 / 16 / 32-bar phrases (only when they are regular). **Drops** are found from energy tiers and placed on the bass entry. |
| **Vocals** | Local detection (MusiCNN model + heuristic): clear or faint vocal parts. |
| **Fingerprint** | Per-bar chroma fingerprint, used to spot duplicates and versions of the same track. |

Reproducible 0.6.0 engine measurements, including the vocal detector A/B evaluation and false positives,
are documented in the [0.6.0 validation report](docs/ENGINE_VALIDATION_0.6.0.md) (French).

The analysis queue can be paused, cancelled and retried, and respects a CPU limit. A broken file never
blocks the others. A track that was already analysed and has not changed comes back instantly from the cache.

### 2. Hot cues and memory cues
The cues in the top screenshot are placed from the music: Intro, Vocal, Build, Drop 1, Break, Drop 2,
Mix In / Mix Out, Outro… Each has a **colour per function** (customisable per profile), a **confidence
level** and a **reason** ("bass entry: +12 dB in the low end").

- **Drag** a flag on the waveform to move a cue (snaps to the beat, Alt = free).
- ±1 beat / ±1 bar buttons, rename, recolour, 🔒 lock, ✕ delete.
- **"+ Cue here"** adds a cue of the chosen type (Vocal by default, for when the vocal comes back) on the
  first free pad. When all 8 pads are taken, it becomes a **memory cue**.
- **Memory cues**: cues without a pad, listed under the pads, with the option to assign them to a pad.
  They export as rekordbox memory cues and Traktor stored cues.
- **Vocal cues** — Built-in profiles exclude Vocal suggestions. Enable them in a custom profile or add a
  Vocal cue manually.
- **Overlapping cues** — New cues require an unoccupied position. Moving a cue onto another cue flags
  the duplicate on the pads and in the export preview.
- Undo / redo (⌘Z / ⇧⌘Z). Sections follow movements of Intro, Build, Drop, Break and Outro cues.
- **Learning**: local deletion statistics adjust suggestions and can be reset.

### 3. Structure and vocals
<img src="docs/screenshots/en/structure.png" alt="Structure tab: editable sections and correctable vocal parts" width="100%">

- **Sections**: change type and name, move the start to the bar, split at the playhead, merge. The coloured
  band on the waveform updates.
- **Vocals**: add a part at the playhead, move its start and end, "Vocal ends here", "Vocal pause here",
  mark it clear or faint, create a Vocal cue in one click. Manually edited vocal passages take precedence on re-analysis.

### 4. Loops
Suggested loops (intro, outro, pre-drop, breakdown start), 4 to 64 beats long, with looped preview and
approval. Only approved loops are exported by default. Key **L**: 16-beat loop at the playhead.

### 5. Mixing and transitions
<img src="docs/screenshots/en/mix.png" alt="Mix tab: explained Mix In / Mix Out points and compatible tracks with transition preview" width="100%">

- **Mix In / Mix Out**: explained entry and exit points (phrases, percussion, energy, vocals), turned into a
  cue in one click.
- **Compatible tracks**: key (same, adjacent, relative, energy boost…), BPM gap (half / double time
  included), energy, length of the transition windows. Each match is scored and explained, with warnings
  (two sung parts overlapping, uncertain key…).
- **Transition preview**: plays the end of the current track into the start of the other one. The tempo is
  matched without changing the key, beats are aligned on Mix Out / Mix In, and the crossfade lasts 16 bars.
  The preview is unavailable when the tempo gap exceeds ±8%.

### 6. Suggested mix order
<img src="docs/screenshots/en/order.png" alt="Suggested mix order: scored and explained transitions, a hard one flagged" width="100%">

“Mix order…” proposes an order for the tracks shown. The proposed order can be edited before export.

- **Energy arc**: gradual rise (peak at three quarters, then a slight cool-down), waves, or free (key and
  tempo only).
- **Opener**: automatic or manual selection of the starting track.
- Each transition is **scored out of 100 and explained**. **Hard** transitions (clashing keys, tempo gap
  > 8%) are highlighted.
- Move tracks up / down, listen to each transition (🎧), open a track, **copy the list**.
- **Export this set…**: creates a named playlist in the displayed order.

### 7. Library
- Sortable, filterable list (title, artist, key, BPM) with Camelot key colours, energy, a cue thumbnail and
  reliability.
- **Watched folders**: a file copied into a watched folder is analysed automatically once the copy has
  finished.
- **Duplicates**: exact duplicates, the same recording in another format, related versions (remix, edit),
  found with the acoustic fingerprint. Detection leaves the source files intact.
- **Preparation profiles** — Mainstage, House, Tech House, Techno, Trance, Hard dance, Drum & Bass,
  Bass / breaks / garage, Afro / Latin / global, Open Format, Fixed pads and custom profiles. They control
  the BPM range, rhythmic assumptions, cues, loops and transitions. Key detection remains independent
  from the editorial genre.
- **Fixed pads** assigns pads A through H to Intro, Build 1, Drop 1, Break, Build 2, Drop 2,
  Outro and Mix Out. If a cue is missing, its pad stays free.
- **Review** — Use “To review” to find tracks worth checking and “Missing files” to see unavailable
  paths. Mark tracks as checked after listening.
- **References**: "Validate as reference" saves a track reviewed by listening. References measure the
  engine's accuracy (`npm run eval`).

Use the **metronome** to check the grid by ear, with an accented downbeat.
**Mark checked and go to next track** checks off the current track and opens the next track in the list.

**Quick check** plays four bars with the metronome at the beginning, first drop — or the high point of a
track without a drop — and end. Beatport genre, rhythm, version, vocals and perceived energy feed the local
reference corpus. With the panel focused, use **1 / 2 / 3** to listen, **T** to set the downbeat and **V**
to validate, save the reference and move on.

Select tracks using their checkboxes, Ctrl/⌘-click or Shift-click. Right-click the selection to re-analyze or remove it.
Open **Prepare › Compare re-analysis…** to listen to changed tracks before and after and restore the
previous analysis for each track.

**Crates** stores selections as local, ordered lists. Tracks can be added through the context menu. A crate can filter the library or be exported as a named playlist. Export also accepts the current selection.

### 8. Export to DJ software
<img src="docs/screenshots/en/export.png" alt="CueKoda export dialog" width="100%">

The **“Export…”** dialog lists the fields transferred and displays import instructions for the selected software.

| Software | File written | BPM / grid / key | Hot cues, names | Colours | Memory cues | Loops |
|---|---|---|---|---|---|---|
| **rekordbox** | rekordbox XML | ✓ (multi-tempo grid) | ✓ | ✓ | ✓ | ✓ |
| **Traktor Pro** | Traktor NML | ✓ (single tempo) | ✓ | — (colour by type) | ✓ (padless cues) | ✓ |
| **Engine DJ** (Denon, Numark, Rane) | rekordbox XML | depends on Engine DJ | depends on Engine DJ | ? | ? | ? |
| **VirtualDJ** | rekordbox XML | depends on VirtualDJ | depends on VirtualDJ | ? | ? | ? |
| **djay Pro** | rekordbox XML | depends on djay | depends on djay | ? | ? | ? |
| **Serato** | M3U8 | — | — | — | — | — |

**Useful options**:
- **"E8 · 8B · Vocal" comment** (on by default): energy, Camelot key and vocals written to the Comments field,
  for sorting and filtering in the DJ software. "Vocal" or "Instru" is only written on
  clear evidence.
- **Export a set**: from "Mix order…", "Export this set…" creates a named playlist with the tracks in the displayed order.
- **Serato / M3U8**: writes an ordered UTF-8 playlist that references audio files without modifying the
  Serato database. Grids and cues still need to be checked in Serato.

In Traktor, AutoGrid occupies button 1. CueKoda fills buttons 2–8 in pad order, skipping cues
at the first downbeat. The Traktor button preview shows all eight buttons and the stored markers for the
current export options. Only approved loops are exported by default.

Use **“Import collection…”** to bring a rekordbox XML or Traktor NML collection into CueKoda. Imported
cues are locked and suggestions fill free pads. Import can also apply the BPM and first grid marker.
See the [export and import matrix](docs/MATRICE_EXPORT.md) (French).

Export safety: CueKoda writes a **new collection file** and leaves the DJ software database intact
(`master.db`, `collection.nml`). An existing file is backed up first.

### 9. Settings, updates and language

- **About › Updates** — The optional start-up check and “Check now” use public GitHub releases without sending
  library data. Installation requires a click and a file matching both the expected size and a valid
  SHA-256 digest. The digest checks download integrity. See [distribution decisions](docs/DISTRIBUTION.md) (French).
  - **Windows**: silent install, then restart.
  - **macOS**: the old version goes to the Trash, the new one takes its place and restarts.
- **Language**: French or English, applied the next time you open CueKoda. Cue names are preserved in their original language.
- **Theme**: dark (default), light or system. Also: number of parallel analyses, watched folders, learning,
  profiles.
- **About** presents the author, technologies, licence and credits, with links to the source code, issue
  tracker and the project's Ko-fi page.

Use the library selector to switch between Camelot and Open Key (Traktor).
For example, **5A** and **10m** both mean **C minor**. Search accepts both codes.

## Keyboard shortcuts
| Key | Action |
|---|---|
| Space | Play / pause |
| ← / → | One bar back / forward (Shift: one beat) |
| ↑ / ↓ | Previous / next track |
| 1 … 8 | Jump to hot cue A … H |
| Shift + 1 … 8 | Set hot cue A … H at the playhead |
| C / M | Add a cue (first free pad, else memory cue) / a memory cue |
| , / . | Move the selected cue by one beat (Shift: one bar) |
| Ctrl / ⌘ + A | Select all visible tracks |
| Shift + ↑ / ↓ | Extend track selection |
| Delete | Remove selected tracks in the library, or delete a cue in the editor |
| L | 16-beat loop at the playhead |
| + / − / 0 | Zoom in / out / whole track |
| ⌘Z / ⇧⌘Z | Undo / redo |
| ⌘E | Export |
| ⌘ / Ctrl + F | Filter the library |
| ? | Help |

## Privacy and safety
- Local analysis: no file and no library data is ever sent online.
- The optional update check connects to GitHub.
- Audio files are never modified, moved or deleted. Duplicates are flagged, never removed.
- Exports write a new file and back up any existing destination file. The DJ software database is left intact.

## For developers

```bash
npm install
```

```bash
npm start
```

| Command | Purpose |
|---|---|
| `npm run test:all` | Typecheck, unit tests, end-to-end test on synthetic tracks |
| `npm run test:regression` | Re-analyses `samples/` and compares with `tests/baselines/samples.json` |
| `npm run smoke` | Starts the real Electron app (hidden window) and drives the UI |
| `npm run eval` | Measures engine accuracy on tracks validated as references |
| `npm run eval:dj` | Evaluates the DJ corrections on three tracks supplied locally in `samples/` |
| `npm run offset-test` | Generates click tracks and XML/NML collections for measuring import offsets |
| `npm run dist:mac` / `dist:win` | Builds the installers locally |

The command line uses the same engine:

```bash
npm run build && node dist/cli/cli.js ~/Music/MyFolder --profile house --out output
```

**Architecture**
```
src/core/       pure engine: decoding, tempo, grid, key, energy, structure, cues, loops, mix, profiles,
                merge, matching, mix order, transitions, duplicates, learning, export/
src/main/       Electron: persistent library, cache, analysis queue (workers), watched folders, updater
src/renderer/   UI (library, analysis view, dialogs): plain HTML / CSS / TypeScript, no framework
src/shared/     IPC types, update logic, translation
src/test/       unit, end-to-end, regression, diagnostics
```

**Stack and third-party licences**: Electron 45, TypeScript, esbuild, electron-builder; Essentia.js
(AGPL-3.0), ffmpeg-static (GPL binary), music-metadata, ONNX Runtime (MIT), TensorFlow.js
(Apache-2.0, fallback) and the `voice_instrumental-musicnn-msd-2` model from the Music Technology Group
(UPF). Distributed inference uses `onnxruntime-node` on CPU first; the original TensorFlow.js graph remains
available as a local fallback. See the [licence](#licence).

## Licence
CueKoda is free software under the **GNU AGPL v3 or later** ([LICENSE](LICENSE)). The licence governs use, modification and distribution, including source availability for modified versions offered as a network service. Copyright © 2026 Hadr1en.

Third-party components, each under its own licence: Essentia.js (AGPL-3.0), ffmpeg-static (GPL binary),
ONNX Runtime (MIT), TensorFlow.js (Apache-2.0), music-metadata (MIT) and Electron (MIT). The `voice_instrumental-musicnn-msd-2` vocal model from
the Music Technology Group (UPF) has its own terms, including a noncommercial clause.
See the [note on the model licence](docs/DISTRIBUTION.md#décisions-avant-diffusion) (French).

## Logo
The *coda* ring ("Koda") holds a waveform whose white centre bar marks the cue point. Sources in
[assets/logo](assets/logo).
