# <div align="center"><img src="./assets/favicon.svg" width="68" height="68" alt="Ashen Veil Emblem" /><br/>ASHEN VEIL</div>

<div align="center">

**A light where none remains.**  
*A dark-fantasy, low-poly 3D Action RPG built entirely on the open web — zero gigabyte downloads, zero build steps, and zero dependencies to play at a fluid 60 FPS.*

[![Tests Passing](https://img.shields.io/badge/tests-26%20passed-brightgreen?style=for-the-badge&logo=github)](https://github.com/goateddhleminh/Ashen-Veil)
[![Version](https://img.shields.io/badge/version-v1.21.3-gold?style=for-the-badge)](https://github.com/goateddhleminh/Ashen-Veil/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![Three.js](https://img.shields.io/badge/Three.js-r0.170.0-black?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![Web Audio API](https://img.shields.io/badge/Web_Audio_API-Hardware_Accelerated-red?style=for-the-badge&logo=soundcharts)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![Vanilla JS](https://img.shields.io/badge/Zero_Build-Vanilla_ESM-yellow?style=for-the-badge&logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)

<br/>

[🎮 **Play Live Demo**](https://goateddhleminh.github.io/Ashen-Veil/) &nbsp;&nbsp;|&nbsp;&nbsp; [📖 **Architecture**](#-tech-stack--architecture) &nbsp;&nbsp;|&nbsp;&nbsp; [⚡ **Quick Start**](#-frictionless-quick-start--60s) &nbsp;&nbsp;|&nbsp;&nbsp; [🐛 **Report Bug**](https://github.com/goateddhleminh/Ashen-Veil/issues)

<br/>

<a href="https://goateddhleminh.github.io/Ashen-Veil/">
  <img src="./docs/screenshots/hud-after-1920.png" width="92%" alt="Ashen Veil Gameplay HUD & Combat Viewport" style="border-radius: 8px; box-shadow: 0 10px 30px rgba(0,0,0,0.8);" />
</a>

</div>

---

## ⚡ Executive Summary

Traditional desktop Action RPGs demand massive 40GB+ downloads, proprietary launchers, and high-end discrete GPUs. **Ashen Veil** proves that modern browser standards can deliver a deep, atmospheric ARPG experience inspired by *Diablo IV*, *Path of Exile*, and *MU Online* directly inside a standard web browser.

By leveraging **Three.js** with procedural low-poly geometry, the **Web Audio API** with prioritized 8-voice polyphony, and hardware-accelerated **CSS glassmorphism**, Ashen Veil achieves sub-second load times and sustained 60 FPS performance on lightweight hardware without a single npm package or bundler pipeline.

---

## ⚔️ Core Features

- **⚡ Zero-Build Serverless Architecture**: Native ES Modules and CDN-pinned Three.js (`r0.170.0`). No Node.js compilation, Webpack, Vite, or dependencies needed to run or deploy. Hostable on GitHub Pages, Netlify, or any static CDN.
- **🛡️ 3 Distinct Classes & Specializations**: Choose the **Warrior** (*Whirlwind, Shield Charge, Cataclysm*), **Mage** (*Frost Nova, Chain Lightning, Starfall*), or **Archer** (*Piercing Volley, Dash, Arrowstorm*). Each class features a dedicated primary resource, custom attack intervals, and a 9-node specialization talent tree.
- **💎 Diablo-Grade Itemization & Economy**: 6 gear slots (*Weapon, Armor, Helm, Gloves, Boots, Ring*) rolling across 4 rarity tiers (*Common, Magic, Rare, Legendary*) with randomized ±15% affixes. Includes an expandable 500-slot backpack, personal vault stash, bulk salvage, talent respecs, and automated gem/diamond auto-selling.
- **🗺️ 3-Region Campaign & 100-Tier Expeditions**: Battle through the *Forgotten Graveyard*, *Cinder Marsh*, and *Hollow Citadel* across Normal, Nightmare, and Hell difficulties. Complete the campaign to unlock Endgame Expeditions featuring rotating challenge modifiers, bounties, and scaling guardian encounters.
- **🤖 Dual-Control Paradigm (Manual & Autonomous AI)**: Seamlessly toggle between responsive manual controls (click-to-move, directional dodge roll, mouse-targeted spellcasting) and intelligent client-side Automation that evades boss telegraphs, gathers loot, prioritizes cooldowns, and auto-equips upgrades.
- **✨ AAA Dark-Fantasy Glassmorphic UI**: High-contrast Cinzel serif display typography, dynamic liquid health and mana orbs with low-life pulse warnings, radial cooldown sweep overlays, paper-doll gear matrix, and a real-time HUD Quests tracker with live Quick Claiming.

---

## 🏗️ Tech Stack & Architecture

### System Stack Matrix

| Layer | Technology | Implementation Details |
| :--- | :--- | :--- |
| **3D Rendering** | Three.js `r0.170.0` | Procedural meshes, fixed 55° isometric top-down camera, dynamic point lights & fog |
| **Audio Engine** | Web Audio API | Hardware-accelerated 8-voice polyphonic bus, positional SFX buffers & procedural synth fallback |
| **User Interface** | HTML5 / Modern CSS3 | Glassmorphism (`backdrop-filter`), CSS custom property tokens, Cinzel & Inter typography |
| **Simulation Core** | Vanilla ES6+ Modules | Fixed 60Hz delta accumulator, spatial hash collision grid, pooled entities (16 enemies, 32 drops) |
| **Persistence** | Browser `localStorage` | Versioned v2 schema, multi-character slot isolation, atomic JSON serialization, export/import |
| **Quality & Tests**| Node.js + Playwright | 26 automated browser regression suites, strict mitigation contracts & zero runtime errors |

### Architecture Flow

```mermaid
flowchart TD
    subgraph Client ["Client Browser Runtime (Zero-Build)"]
        DOM["index.html + styles.css<br/>(DOM Glassmorphic HUD & Overlays)"]
        Main["src/main.js<br/>(Fixed 60Hz Delta Game Loop)"]
        Three["Three.js (CDN r0.170.0)<br/>(WebGL Procedural Battlefield)"]
        Audio["src/audio.js<br/>(Web Audio API Bus)"]
        Storage["src/save.js<br/>(LocalStorage v2 Store)"]
    end

    subgraph Logic ["Simulation & Subsystems"]
        Input["src/input.js<br/>(Pointer, Raycast & Hotkeys)"]
        Combat["src/combat.js & skills.js<br/>(Damage Math & Cooldown Sweeps)"]
        AI["src/ai.js & enemy-attacks.js<br/>(Telegraphs & Pathfinding)"]
        Loot["src/loot.js & economy.js<br/>(RNG Affixes, Stash & Auto-Sell)"]
        Quests["src/quests.js & event-ui.js<br/>(HUD Quest Tracker & Quick Claim)"]
    end

    Input --> Main
    Main --> Combat
    Main --> AI
    Combat --> Loot
    Combat --> Audio
    Combat --> Quests
    Quests --> DOM
    Combat --> DOM
    Main --> Three
    Main --> Storage
    Storage <--> Main
```

---

## ⚡ Frictionless Quick Start (< 60s)

Because Ashen Veil runs on pure native Web Standards, setup requires **zero compilation** and **zero package installations**.

### Prerequisites
- Any modern desktop browser with WebGL 2.0 support (Chrome, Edge, Firefox, Brave, Safari).
- Keyboard & Mouse (desktop only; mobile touch not supported).

### Installation & Local Run

```bash
# 1. Clone the repository
git clone https://github.com/goateddhleminh/Ashen-Veil.git
cd Ashen-Veil

# 2. Start any local static HTTP server (choose one):

# Option A: Python 3 (Built-in)
python -m http.server 8080

# Option B: Node.js (npx)
npx serve . -l 8080

# Option C: PHP (Built-in)
php -S localhost:8080

# 3. Open your browser
# Navigate to: http://localhost:8080
```

> [!IMPORTANT]
> Browsers restrict ES module loading and Web Audio initialization when launched via the `file://` protocol. Always serve the project directory over a local or remote `http(s)://` server.

### Configuration & Storage Flags

| Key / Parameter | Scope | Description | Default |
| :--- | :--- | :--- | :--- |
| `?release=<hash>` | URL Query | Optional cache-buster parameter for live GitHub Pages deployment assets | `latest` |
| `ashenv:settings` | `localStorage` | Audio volumes, motion reduction toggle, visual shadows, and auto-sell rules | `Auto-configured` |
| `ashenv:save:v2:{class}` | `localStorage` | Durable save state containing level, attributes, talent trees, inventory, and campaign | Isolated per class |

---

## 🎮 Controls & Keybindings

<div align="center">

| Key | Binding | Function |
| :---: | :--- | :--- |
| <kbd>Left Click</kbd> | Mouse Primary | Move / steer character in Manual mode; click ground label to collect loot |
| <kbd>Right Click</kbd> | Mouse Secondary | Basic attack nearby target in range (does not break defensive position) |
| <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> <kbd>4</kbd> | Ability Keys | Cast class skills 1–4 aimed toward the mouse cursor |
| <kbd>Space</kbd> | Evasion | Directional dodge roll (grants temporary invulnerability frames) |
| <kbd>Q</kbd> | Vitality Flask | Drink healing potion (restores 45% maximum health; 4s cooldown) |
| <kbd>E</kbd> | Interaction | Activate shrines, open chests, or step through stage waypoints |
| <kbd>C</kbd> | Character Sheet | Open paper-doll equipment, attributes, combat stats, and talent tree |
| <kbd>I</kbd> | Backpack | Open inventory grid, item comparisons, filtering, and auto-sell rules |
| <kbd>B</kbd> | Sanctuary Shops | Open merchant barter, personal stash vault, and forge upgrade services |
| <kbd>J</kbd> | Realm Events | View seasonal milestones, 7-day trials, and the Infernal Tower |
| <kbd>M</kbd> | Journey Map | Open sanctum waypoints and campaign travel panel |
| <kbd>Esc</kbd> | Menu / Pause | Toggle active modal close or pause gameplay loop |

</div>

---

## 📂 Project Directory Tree

```ascii
Ashen-Veil/
├── assets/                          # Static audio, vector icons and class portraits
│   ├── classes/                     # Illustrated class emblem cards (Warrior, Mage, Archer)
│   ├── icons/skills/                # Painterly beveled action skill icons
│   ├── sfx/mono/                    # Pre-decoded low-latency CC0 WAV combat sound samples
│   ├── svg/                         # Dark-fantasy filigree frames, currency & stat icons
│   ├── favicon.svg                  # High-contrast SVG browser tab logo emblem
│   └── logo.png                     # Master 512x512 dark-fantasy brand crest
├── docs/                            # Screenshots, specifications, and architecture notes
│   └── screenshots/                 # High-resolution 1080p verification renders
├── src/                             # Core game engine & modular game subsystems (ESM)
│   ├── ai.js                        # Threat calculation and obstacle-avoidance pathfinding
│   ├── audio.js                     # Web Audio API polyphonic voice bus & synthesis
│   ├── combat.js                    # Damage resolution, armor mitigation formula & hit-stop
│   ├── event-ui.js                  # HUD Quests tracker, Quick Claim button & events panel
│   ├── events.js                    # Seasonal milestones, rookie trials & Infernal Tower
│   ├── items.js                     # Item factory, affix rolls (±15%) & legendary properties
│   ├── main.js                      # Composition root, fixed 60Hz loop & state coordinator
│   ├── progression.js               # Level caps, stats, paperdoll equipment & potion charge
│   ├── quests.js                    # Regional campaign quests and unlock requirements
│   ├── regions.js                   # Graveyard, Marsh, Citadel stage layout definitions
│   ├── save.js                      # LocalStorage v2 serialization, validation & migration
│   └── ui.js                        # Modal controller, liquid health/mana orbs & focus trap
├── tests/                           # Headless Playwright and Node.js regression suites
│   ├── logic_check.mjs              # Pure deterministic balance & progression checks
│   ├── events_ui_browser.py         # Headless browser verification of event interactions
│   ├── local_live_check.py          # Full end-to-end user journey browser automation
│   └── phase3_browser.py            # Master runner for all 26 browser integration checks
├── favicon.ico                      # Root multi-resolution ICO (16x16 through 64x64)
├── index.html                       # Entry point, HTML5 canvas mounting & HUD overlays
├── styles.css                       # Dark-fantasy design system tokens & glassmorphic UI
└── LICENSE                          # Open-source MIT License
```

---

## 🧪 Verification & Quality Assurance

Ashen Veil ships with a rigorous test suite covering pure deterministic logic, memory limits, and real-browser interactions powered by Playwright.

```bash
# Run unit progression, economy and balance checks:
node tests/logic_check.mjs
node tests/events_check.mjs
node tests/economy_check.mjs
node tests/progression_check.mjs

# Run full headless browser integration suite (26 suites):
python tests/phase3_browser.py
```

- **Layout Stability**: Formally verified zero-overflow bounds across `1280×720`, `1920×1080`, `2560×1080`, and `720×720` viewport ratios.
- **Resource Constraints**: Capped 16 pooled active enemy models, 32 pooled ground drops, and 8 shared concurrent audio voices to prevent garbage collection spikes.

---

## 🗺️ Roadmap & Milestones

- [x] **Procedural 3D Battlefield Engine**: Low-poly geometry, fog, and fixed 55° camera.
- [x] **Tri-Class Progression System**: Warrior, Mage, and Archer with 9 unique talents each.
- [x] **Deep Itemization & Loot**: 4 rarity tiers, random affixes, and legendary mechanics.
- [x] **Endgame Expeditions & Infernal Tower**: Scaling 100-tier dungeon runs with rotating modifiers.
- [x] **AAA Dark-Fantasy Glassmorphic Redesign**: Complete visual overhaul inspired by Diablo IV.
- [x] **In-Game HUD Quick Claim**: Real-time quest claiming without navigating away from combat.
- [x] **Branded SVG Favicon & Identity**: Crisp browser tab crest and vector logo set.
- [ ] **Multiplayer Co-op Protocol**: WebRTC peer-to-peer 2-player campaign co-op sessions.
- [ ] **Procedural Dungeon Rooms**: Graph-based room layout generation with destructible barriers.
- [ ] **Gamepad API Integration**: Native Xbox/PlayStation controller support with analog aiming.

---

## 🤝 Contributing

Contributions are warmly welcomed! To contribute:

1. **Fork** the repository ([https://github.com/goateddhleminh/Ashen-Veil/fork](https://github.com/goateddhleminh/Ashen-Veil/fork)).
2. **Create a Feature Branch**: `git checkout -b feat/epic-mechanic`.
3. **Commit Your Changes**: Follow [Conventional Commits](https://www.conventionalcommits.org/) (e.g. `feat(combat): add dual-wield animation`).
4. **Verify Tests**: Ensure `node tests/logic_check.mjs` and browser suites pass cleanly.
5. **Open a Pull Request**: Submit your PR with a concise description of changes and test results.

---

## 📜 License & Credits

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full details.

- **Engine**: Three.js by Mr.doob and community (MIT).
- **Typography**: Cinzel Decorative & Inter via Google Fonts (OFL).
- **Audio Assets**: CC0 sound recordings detailed in [`AUDIO-CREDITS.md`](AUDIO-CREDITS.md).

---

<div align="center">
  <sub>Built with pure passion for the golden era of isometric action RPGs.</sub><br/>
  <sub>© 2026 Ashen Veil Project. A light where none remains.</sub>
</div>
