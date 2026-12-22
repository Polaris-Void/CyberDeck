<div align="center">

English | [فارسی](README.FA.md)

</div>

# CyberDeck — Single-File Hacker Desktop Environment Simulator

A complete hacker-style desktop environment that ships as **one self-contained `index.html`** — no build step, no dependencies, no server.

Open it from `file://` or drop it on any static host (GitHub Pages included) and the whole console boots in your browser.

![CyberDeck preview](preview.png)

---

## ✨ Features

- **🖥️ 8 working apps:** Terminal (virtual shell with `help`, `scan`, `trace`, `neofetch`), Net Monitor, Net Map (~70-node global uplink grid), File System (persistent VFS), Crypto Lab (WebCrypto hashes + codecs), Sys Monitor (your real hardware telemetry), Radar Scope and the War Room.
- **🚀 War Room with per-country AI:** every country carries its own simulated military profile (ARMY / AIR / NAVY / NUCLEAR / CYBER), fires ballistic, drone, air, ground, naval and nuclear strikes, answers back with strength-scaled retaliation, and can fight itself in AUTO WAR mode.
- **🪟 Windows-style snapping:** drag any window to the top/left/right/bottom edge or a corner for maximize/half/quarter, ghost preview included; MIN·ALL / MAX·ALL / TILE from the bottom tray.
- **🌍 8 interface languages:** English (default), Русский, 中文, فارسی, Français, Deutsch, Português, Español — the entire UI, tooltips, terminal help and even country names on the maps flip instantly.
- **🎚️ Fixed render quality:** 1080p by default (720p–4K selectable) and never auto-degrades; **sound at 100%** with per-category toggles, all synthesized with WebAudio.
- **🗺️ Maps with live labels:** localized country names everywhere, hover cards, equator-line and center-logo toggles, danger mode with klaxon and DEFCON.
- **🛡️ Zero telemetry:** everything runs client-side; nothing ever leaves the browser.

---

## 📋 System Requirements

- **Browser:** any modern browser (Chrome, Edge, Firefox, Safari).
- **Installation:** none — no build tools, no network required.
- **Fonts:** Google Fonts is optional; the console falls back to local fonts when offline.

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
open terminal|war|radar|settings
```

---

## 🌍 Languages

Switch instantly from the globe button in the top bar or from Settings. Persian (`FA`) renders fully right-to-left with the Vazirmatn font. Your language choice persists between visits.

---

## ⚙️ Configuration

- `GITHUB_REPO_URL` — the toolbar GitHub button opens the repository URL set in the source (empty = not linked).
- **Settings app** — language, render quality, sound categories, map toggles, window commands, data wipe.
- Everything persists in `localStorage`; **Settings → WIPE ALL DATA** resets the console completely.

---

## 🔒 Privacy

The Sys Monitor reads your GPU string, cores, memory hints, connection and battery through standard browser APIs **locally** — nothing is uploaded anywhere, ever. All "hacker activity", including every military figure in the War Room, is simulation for atmosphere.

---

## About

CyberDeck is a love letter to the phosphor-green terminal era: CRT scanlines, matrix rain, blinking cursors and a world map that fights back. Boot it, snap some windows, start a war — and don't forget to try `neofetch`.
