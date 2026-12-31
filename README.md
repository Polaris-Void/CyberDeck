<div align="center">

English | [فارسی](README.FA.md)

</div>

# CyberDeck — Single-File Hacker Desktop Environment Simulator

A complete hacker-style desktop environment that ships as **one self-contained `index.html`** — no build step, no dependencies, no server.

Open it from `file://` or drop it on any static host (GitHub Pages included) and the whole console boots in your browser.

<img src="PREVIEW.png" alt="CyberDeck — hacker desktop console" width="100%">

**V6 · 8 apps + Settings · 8 languages · ≈504 KiB**

[![offline 100%](https://img.shields.io/badge/offline-100%25-0b7d72)](#-privacy)
[![one HTML file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#-how-to-use)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#-privacy)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#-features)
[![8 languages](https://img.shields.io/badge/i18n-8%20languages-d4a72c)](#-languages)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

**▶ [Open online](https://polaris-void.github.io/CyberDeck/)** · **⬇ [Download CyberDeck.html (V6)](https://github.com/Polaris-Void/CyberDeck/releases/download/V6/CyberDeck.html)** · [Features](#-features) · [Terminal quick start](#-terminal-quick-start)

---

## ✨ Features

- **🖥️ 8 working apps + Settings:** Terminal (virtual shell with `help`, `scan`, `trace`, `neofetch`), Net Monitor, Net Map (~70-node global uplink grid), File System (persistent VFS), Crypto Lab (WebCrypto hashes + codecs), Sys Monitor (your real hardware telemetry), Radar Scope, the War Room and Settings.
- **🚀 War Room with per-country AI:** every country carries its own simulated military profile (ARMY / AIR / NAVY / NUCLEAR / CYBER), fires ballistic, drone, air, ground, naval and nuclear strikes, answers back with strength-scaled retaliation, and can fight itself in AUTO WAR mode.
- **🪟 Windows-style snapping:** drag any window to the top/left/right/bottom edge or a corner for maximize/half/quarter, ghost preview included; MIN·ALL / MAX·ALL / TILE from the bottom tray.
- **🌍 8 interface languages:** English (default), Русский, 中文, فارسی, Français, Deutsch, Português, Español — the entire UI, tooltips, terminal help and even country names on the maps flip instantly.
- **🎚️ Fixed render quality:** 1080p by default (720p–4K selectable) and never auto-degrades; **sound at 100%** with per-category toggles, all synthesized with WebAudio.
- **🗺️ Maps with live labels:** localized country names everywhere, hover cards, equator-line and center-logo toggles, danger mode with klaxon and DEFCON.
- **🛡️ Zero telemetry:** everything runs client-side; nothing ever leaves the browser.

---


<table width="100%">
<thead><tr><th align="left">App</th><th align="left">What it does</th></tr></thead><tbody>
<tr><td align="left"><strong>Terminal</strong></td><td align="left">Virtual shell — <code>help</code>, <code>scan</code>, <code>trace</code>, <code>neofetch</code>, themes, app launching</td></tr>
<tr><td align="left"><strong>Net Monitor</strong></td><td align="left">Live simulated network traffic</td></tr>
<tr><td align="left"><strong>Net Map</strong></td><td align="left">~70-node global uplink grid with localized country labels</td></tr>
<tr><td align="left"><strong>File System</strong></td><td align="left">Persistent virtual file system in <code>localStorage</code></td></tr>
<tr><td align="left"><strong>Crypto Lab</strong></td><td align="left">WebCrypto hashes and codecs</td></tr>
<tr><td align="left"><strong>Sys Monitor</strong></td><td align="left">Your real hardware telemetry, read locally</td></tr>
<tr><td align="left"><strong>Radar Scope</strong></td><td align="left">Sweeping radar display</td></tr>
<tr><td align="left"><strong>War Room</strong></td><td align="left">Per-country military AI, strikes, retaliation, AUTO WAR, DEFCON &amp; klaxon</td></tr>
<tr><td align="left"><strong>Settings</strong></td><td align="left">Language, render quality, sound categories, map toggles, data wipe</td></tr>
</tbody></table>

## 📋 System Requirements

- **Browser:** any modern browser (Chrome, Edge, Firefox, Safari).
- **Installation:** none — no build tools, no network required.
- **Fonts:** none to install and none downloaded — Vazirmatn (Persian) is embedded in the file; the mono face uses locally installed fonts only.

---

## 🚀 How to Use

### 1. Run it locally

1. Download the repository (or just `index.html`).
2. Open `index.html` in your browser — that's it.

### 2. Host it on GitHub Pages

1. Repository **Settings → Pages → Source: `main` / root**.
2. Open `https://<user>.github.io/<repo>/` — the console boots in English and greets you with a ready toast.

---

## ⌨️ Terminal Quick Start

```text
help                 full command list
neofetch             system summary card
scan <ip>            simulated port sweep
trace <ip>           route trace animation
theme green|amber|ice|red
open terminal|strike|radar|settings
```

---

## 🌍 Languages

Switch instantly from the globe button in the top bar or from Settings. Persian (`FA`) renders fully right-to-left with the Vazirmatn font. Your language choice persists between visits.

---

## ⚙️ Configuration

- `GITHUB_REPO_URL` — the toolbar GitHub button opens the repository URL set in the source.
- **Settings app** — language, render quality, sound categories, map toggles, window commands, data wipe.
- Everything persists in `localStorage`; **Settings → WIPE ALL DATA** resets the console completely.

---

## 🔒 Privacy

The Sys Monitor reads your GPU string, cores, memory hints, connection and battery through standard browser APIs **locally** — nothing is uploaded anywhere, ever. All "hacker activity", including every military figure in the War Room, is simulation for atmosphere.

---

## About

CyberDeck is a love letter to the phosphor-green terminal era: CRT scanlines, matrix rain, blinking cursors and a world map that fights back. Boot it, snap some windows, start a war — and don't forget to try `neofetch`.

## Project structure

```
CyberDeck/
├── index.html    ← the whole console (≈504 KiB, runs offline)
├── README.md     ← this file (English)
├── README.FA.md  ← its Persian twin
├── PREVIEW.png   ← console preview (English)
├── PREVIEW.FA.png ← console preview (Persian)
├── LICENSE       ← Apache License 2.0
└── SECURITY.md   ← security policy & legal disclaimer
```

## License

Released under the [Apache License 2.0](LICENSE); see [SECURITY.md](SECURITY.md) for the security policy and disclaimer.
