<p align="center">
  <a href="#tabs">Menu tabs</a> · <a href="#overview">Overview</a> · <a href="#keywords">Keywords</a> · <a href="#setup">Setup</a> · <a href="#reqs">Requirements</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a>
</p>

<h1 align="center">🎛️ Subnautica Menu Cheatz — External Menu for Subnautica on Windows</h1>

[![Download Subnautica Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<p align="center"><b>Nodes, decay and threat markers — the bookkeeping a wipe actually eats.</b></p>
<p align="center"><sub>Menu Cheatz · 2026 edition · Windows 10 / 11 · 64-bit</sub></p>

A menu for Subnautica aimed at the survival loop rather than at duels: resource nodes, base status, crafting costs and threat markers, each as its own tab with its own range.

> **What this is:** an external menu for **Subnautica** — four tabs, a readable config beside the executable, one profile per playstyle, and nothing written outside its own folder.

| | |
|---|---|
| Product | Subnautica Menu Cheatz |
| Type | menu with resource, base and threat layers for a survival game |
| Game | Subnautica |
| Platform | Windows 10 / 11, 64-bit |
| Edition | 2026 |
| Status | Concept build |

---

<a id="tabs"></a>
## ✨ Menu tabs

Four tabs, eight options each. Expand a tab for the full list.

<details>
<summary><b>🎯 Aim</b> — 8 options</summary>

- Maximum engagement distance in metres with a slider
- FOV ring drawn on screen so the boundary is visible
- Prediction for fast lateral movement, per weapon class
- Aim trace readout showing the last engagement inside the menu
- Ignore downed or already-engaged targets toggle
- Per-profile smoothing so a sniper and a rifle never share a curve
- Visibility check so the assist never engages through geometry
- Smoothing curve expressed in milliseconds of travel time

</details>

<details>
<summary><b>👁️ Vision</b> — 8 options</summary>

- Per-element toggles — every marker is its own switch
- Preset cycling hotkey for different engagement ranges
- Skeleton distance scaling for long-range readability
- Minimal mode — two colours, boxes only, one hotkey
- Vehicle and emplacement markers by type
- Last-known-position ghosts that fade after a few seconds
- Item rarity colours you define yourself
- Box thickness, fill opacity and distance fade controls

</details>

<details>
<summary><b>🛠️ Base & craft</b> — 8 options</summary>

- Per-base profile slots
- Upkeep and decay timer
- Structure placement grid
- Resource node tiers by type
- Building cost estimate before placing
- Storage capacity warnings
- Material requirement list per recipe
- Craft queue and timer readout

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Plain-text config files you can diff and back up
- Clean exit with no background process left behind
- Menu FPS counter with a toggle
- Applied-module log so you can see what was on at the time
- Panel repositioned per monitor and remembered
- Log viewer with severity filtering
- Multi-profile slots for different playstyles
- Menu scale, opacity and theme controls

</details>

---

<a id="overview"></a>
## 📖 Overview

Survival games are lost to bookkeeping. A wipe disappears into farming, smelting, sorting and repairing, and none of that is the interesting part. The menu automates the reading — what is nearby, what is full, what is about to decay — and leaves the decisions to you.

A note on the external design: the menu runs as its own process, draws over the game window, and reads only what it needs. That is why the build ships as a folder with a launcher rather than a patched binary — and it is also why the whole thing can be removed with one directory delete, leaving nothing in the registry.

The honest boundary: this is a concept build. Behaviour follows the game's own patches, specific version numbers are not promised, and a value a patch changes has to be re-checked in the config.

---

<a id="edition"></a>
## 🆕 2026 Edition — What Changed

- Menu rebuilt as a single external process — the game is read, never patched
- Tabs replaced the old flat list, with a search field across every module
- Profiles now store the whole layout instead of one tab's values
- Config split into plain-text files beside the launcher
- Panic key rebound to a single press with a full reset of every tab

---

<a id="keywords"></a>
## 🔍 SEO Keywords

subnautica menu cheatz, subnautica menu cheats, subnautica cheat menu, subnautica mod menu, subnautica menu, subnautica cheats, subnautica hacks, subnautica cheat panel, subnautica cheat download, subnautica menu download 2026, subnautica cheats 2026, subnautica esp, subnautica esp download, subnautica wallhack, subnautica wallhack download, subnautica aimbot

subnautica aimbot download, subnautica radar, subnautica radar download, subnautica resource esp, subnautica resource esp download, subnautica node esp, subnautica node esp download, subnautica base helper, subnautica base helper download, subnautica raid helper, subnautica raid helper download, subnautica no recoil, subnautica no recoil download, subnautica mod menu download, subnautica cheat panel download, subnautica external menu

subnautica external menu download, subnautica craft helper, subnautica craft helper download, subnautica durability, subnautica durability download, subnautica cheat features, subnautica menu tabs, subnautica cheat overlay, subnautica external overlay, subnautica cheat config, subnautica cheat profile, subnautica menu settings, subnautica cheat guide, subnautica cheat setup, subnautica cheat tutorial, subnautica cheat not working

subnautica cheat update, subnautica cheat reddit, subnautica cheat github, subnautica cheat working, subnautica menu cheatz download, subnautica best cheats, subnautica cheat pc, subnautica cheat windows 10, subnautica cheat windows 11, subnautica cheat system requirements

---

<a id="setup"></a>
## 📥 Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Subnautica and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

- **Not into Program Files.** Windows protects the folder and the menu needs write access to `config/`.
- **Antivirus exclusions** if the launcher is flagged — packed executables attract heuristic hits.
- **Keep a default profile.** An untouched layout is the only honest baseline for comparison.

## Files

```text
subnautica-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

---

<a id="reqs"></a>
## 🖥️ Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 8 GB | 16 GB |
      | GPU | Any DirectX 11 capable | Any dedicated GPU |
| Privileges | Administrator | Administrator |

---

<a id="fix"></a>
## 🛠️ Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add the folder to exclusions |
| Overlay not visible | Start the menu before the game window appears |
| Aim feels too strong | Raise smoothing and lower the FOV radius |
| Vision tab costs frames | Reduce draw distance and disable skeletons |
| Keys stop responding | Keep the game window focused; check the hotkey editor |
| Menu key does nothing | The bind was changed — reset `keys.ini` |
| Settings not saved | The folder is read-only; move it out of Program Files |
| Nothing works after a patch | A patch shifted values; check for a refreshed build |

---

<a id="faq"></a>
## ❓ FAQ

**Does it automate gameplay?**  
No. It reports state — nodes, timers, capacities — and leaves the actions to you.

**Does it work on modded servers?**  
Layer behaviour depends on what the server exposes; treat modded servers as best-effort.

**Can I keep a profile per base?**  
Yes, and switching is a hotkey.

**What does external mean?**  
The menu is a separate process; the game install is untouched.

**Where is the config stored?**
In `config/` beside the executable, as plain text you can diff and back up.

**How do I remove it?**
Delete the folder. Nothing is registered system-wide and no service remains.

---

[![Download Subnautica Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<p align="center"><sub>Subnautica Menu Cheatz · external menu · 2026</sub></p>
