[README.md](https://github.com/user-attachments/files/35554387/README.md)
# WaveTrace — Music Finder

**Identify music playing in any browser tab** using multiple recognition engines side by side, plus a built-in Audio Editor with DSP cleanup and local AI vocal/instrumental stem separation.

[![Version](https://img.shields.io/badge/version-1.0.5-168af6?style=flat-square)](https://github.com/WavetraceOfficial/Wavetrace/releases/tag/Wavetracetag)
[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-WaveTrace-34a853?style=flat-square)](https://chromewebstore.google.com/detail/wavetrace-%E2%80%94-music-finder/jihpdpacdjjndpcfopkgcbobnnfjfgob)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-0f172a?style=flat-square)](#permissions)
[![Platform](https://img.shields.io/badge/Companion-Windows%20x64-0078d4?style=flat-square)](https://github.com/WavetraceOfficial/Wavetrace/releases/download/Wavetracetag/WaveTrace-Companion-Setup-1.0.5.exe)
[![Privacy Policy](https://img.shields.io/badge/Privacy-Zero%20Tracking-10b981?style=flat-square)](./PRIVACY.md)

---

## Overview

WaveTrace is a Manifest V3 browser extension for **Chrome, Edge, Brave, and Opera** designed to identify songs playing in any browser tab — even when one recognition service misses or the audio is noisy, pitch-shifted, remixed, or hummed.

Instead of locking you into a single recognition backend, WaveTrace queries your enabled providers in parallel, merges and ranks consensus results, and opens direct links to **YouTube**, **Spotify**, or **Apple Music**.

---

## Recognition Engines

| Engine | Runs Via | API Key Needed? | Supports Humming? | Best For |
|---|---|---|---|---|
| **Shazam** | WaveTrace Companion (Windows) | No | No | Fast short clips (3–15s) from mainstream & electronic catalogs |
| **Google Song Search** | WaveTrace Companion + optional Google component (Windows) | No (zero login) | **Yes** | Hard-to-find clips, covers, remixes, live audio, and humming |
| **ACRCloud** | Direct in browser | Your ACRCloud project keys | **Yes** *(with Humming bucket)* | High-accuracy commercial music & query-by-humming |
| **AudD** | Direct in browser | Your AudD API token | No | Fast short clips with broad catalog & direct streaming links |
| **AcoustID** | Direct in browser *(built-in JS Chromaprint)* | Your AcoustID app client key | No | Whole-song fallback ("Ultra" mode) for full recordings |

### Key Highlights
- **Parallel Multi-Engine Consensus:** Enable any combination of engines. WaveTrace runs them concurrently, isolates individual failures, and surfaces early matches as soon as the first provider answers while slower providers keep checking.
- **Short Scan & Ultra Mode:**
  - **Short Scan (8–15s):** Fast recognition for everyday tab audio.
  - **Ultra / Whole-Song Mode (30s–15m):** Runs AcoustID on full tracks directly in the browser (using built-in Chromaprint Algorithm 2 — no external binaries required), with automatic fallback to your enabled Short Scan engines if AcoustID returns no match.
- **Zero-Key Companion Path on Windows:** Install **WaveTrace Companion** once to unlock **Shazam** and optional **Google Song Search** without creating developer accounts or pasting API keys. Supports **Chrome, Edge, Brave, and Opera** automatically.

---

## Built-in Audio Editor & Local AI Tools

Upload any local audio clip (or edit before scanning) directly inside WaveTrace's Audio Editor:

- **Waveform Editing:** Trim, cut/delete selections, adjust volume (`0%–200%` with soft-limiting), peak normalize (`-1 dBFS`), full undo/reset history, and export edited WAV files locally.
- **In-Browser Audio Cleanup DSP:** Reduce hiss, remove `50/60 Hz` mains hum, repair clicks, and enhance vocals or instrumentals directly in the browser without uploading audio to third-party processing servers.
- **Local AI Stem Separation (Vocals + Instrumental):** Separate vocals from instrumentals to isolate hard-to-recognize music behind voice-overs, running 100% locally on your device via:
  - **In-Browser WebGPU / WASM** *(optional one-time `~64 MB` UVR MDX-Net model cached locally in IndexedDB, or import your own `.onnx` model)*, or
  - **WaveTrace Companion** *(native multi-core / GPU acceleration on Windows)*.

---

## Interface & Customization

- **Two Visual Styles:** Switch seamlessly between **Liquid Glass** (translucent panels with soft depth) and **Solid** (clean, opaque, lightweight surface) in **Dark** or **Light** theme.
- **Bilingual UI:** Full **English** and **Italiano** support.
- **Developer Mode / Live Engine Status:** Optional live indicator dots per engine, structured error explanations, and live Google scan progress trace (toggleable off for a minimal view).
- **Optional Local Clip Archiving:** Off by default. Optionally save captured recognition clips locally as WAV files (`%LOCALAPPDATA%\WaveTrace\Clips`).
- **Preferred Music Service:** Prioritize **YouTube**, **Spotify**, or **Apple Music** links on match results.

---

## Installation

### 1. Install the Browser Extension
Install **WaveTrace — Music Finder** from the Chrome Web Store (works on Chrome, Edge, Brave, and Opera):

👉 **[Install WaveTrace on the Chrome Web Store](https://chromewebstore.google.com/detail/wavetrace-%E2%80%94-music-finder/jihpdpacdjjndpcfopkgcbobnnfjfgob)**

### 2. Optional: Install WaveTrace Companion (Windows x64)
Required only if you want **Shazam**, **Google Song Search**, or native Companion acceleration. **AudD, ACRCloud, and AcoustID work 100% inside the browser with no Companion required.**

1. Download the single-file installer from the latest release:
   👉 **[WaveTrace-Companion-Setup-1.0.5.exe](https://github.com/WavetraceOfficial/Wavetrace/releases/download/Wavetracetag/WaveTrace-Companion-Setup-1.0.5.exe)**
2. Run `WaveTrace-Companion-Setup-1.0.5.exe` (no administrator privileges required; installs per-user under `%LOCALAPPDATA%\Programs\WaveTrace Companion`).
3. Choose the components you want:
   - **Core Companion (Shazam):** Lightweight, installs in seconds.
   - **Optional Google Component:** Downloads and configures the headless local Google Song Search runtime automatically — zero Google login required, starts on demand when you scan with Google, and can be shut down anytime from WaveTrace Settings.
4. Return to WaveTrace → **Recognition services** → click **Check local Companion** and enable **Shazam** and/or **Google**.

#### Release `1.0.5` Checksums (SHA-256)
```text
5422ed5ad3b5972031b6d4ff46a2958e33431e0643d00701a1ffc66df5ad2c37  WaveTrace-Companion-Setup-1.0.5.exe
fe20c5491039c6989f6b1c40a4bc12abfe93ebf31fd1b7e52b81154676e12943  WaveTrace-WebStore-1.0.5.zip
```

---

## Setting Up Optional Browser Engines (BYO API Keys)

Open WaveTrace → **Recognition services** (slider icon) to configure any of the pure-browser engines:

- **ACRCloud** *(recorded music + humming)*:
  1. Create a free/trial project in the [ACRCloud Console](https://console.acrcloud.com/) (*Audio & Video Recognition*).
  2. Attach the **ACRCloud Music** bucket (and optionally the **Humming** bucket for humming recognition).
  3. Paste **Host**, **Access Key**, and **Access Secret** into WaveTrace and save.
- **AudD**:
  1. Copy your API token from the [AudD Dashboard](https://dashboard.audd.io/).
  2. Paste it into WaveTrace and save.
- **AcoustID** *(100% in-browser Chromaprint)*:
  1. Register an application at [acoustid.org/new-application](https://acoustid.org/new-application) and copy the **application/client key** (not your personal user submission key).
  2. Paste it into WaveTrace and save.
  3. **Tip for AcoustID:** AcoustID matches full recordings by comparing both the initial fingerprint (from `0:00`) and the track's real total duration. In **Preferences**, set *AcoustID automatic clip termination* close to the song's full length and start capture at `0:00`.

---

## Permissions

WaveTrace requests only the narrow Manifest V3 permissions required to capture active-tab audio and contact the APIs you enable:

| Permission | Purpose |
|---|---|
| `activeTab` | Access only the tab you explicitly click WaveTrace on |
| `tabCapture` | Capture audio from the active tab during a user-initiated scan |
| `offscreen` | Run audio resampling, WAV encoding, Chromaprint, and provider requests reliably in MV3 |
| `storage` | Store your local preferences, match history, and API keys on your device |
| `nativeMessaging` | Communicate with the optional local WaveTrace Companion app on Windows |
| `https://api.acoustid.org/*` | Send Chromaprint fingerprints for lookup when AcoustID is enabled |
| `https://api.audd.io/*` | Send captured audio clips when AudD is enabled |
| `https://*.acrcloud.com/*` | Send captured audio clips to your regional ACRCloud project host when enabled |

---

## Privacy & Security

WaveTrace has **no backend server, no user accounts, no analytics, and no tracking**. Audio is captured only when you press scan, held in memory, and transmitted solely to the recognition engines you explicitly enable.

Read the full **[Privacy Policy](./PRIVACY.md)** for complete details.

---

## Uninstalling

- **Extension:** Right-click WaveTrace in your browser toolbar → **Remove from Chrome** (or remove via `chrome://extensions`). All local storage, credentials, and history are deleted automatically.
- **Companion (Windows):** Run **Uninstall** from *Windows Settings → Apps → WaveTrace Companion* (or re-run the setup EXE). Uninstallation cleanly removes the Companion, Native Messaging registry entries, and any optional local runtime files.

---

## Support & Feedback

- Found a bug or have a feature request? Open an issue in **[GitHub Issues](https://github.com/WavetraceOfficial/Wavetrace/issues)**.
- Enjoying WaveTrace? Leave an honest review on the **[Chrome Web Store](https://chromewebstore.google.com/detail/wavetrace-%E2%80%94-music-finder/jihpdpacdjjndpcfopkgcbobnnfjfgob/reviews)**.
