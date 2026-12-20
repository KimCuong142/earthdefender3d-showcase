<div align="center">

<img src="media/feature-graphic.png" alt="Space Survivor: Planet Defense banner" width="100%" />

<img src="media/icon.png" alt="Space Survivor icon" width="128" />

# Space Survivor: Planet Defense (EarthDefender3D)

**A 3D survivor-style planet defense game for Android, built solo with Unity 6.**
Guard your planet from waves of aliens and giant bosses, build weapon combos, and evolve them into ultimate forms.

[![Unity](https://img.shields.io/badge/Unity-6000.6-black?logo=unity)](#tech-stack)
[![C#](https://img.shields.io/badge/C%23-.NET-512BD4?logo=csharp)](#tech-stack)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](#try-it)
[![Google Play](https://img.shields.io/badge/Google%20Play-Live-414141?logo=googleplay)](https://play.google.com/store/apps/details?id=com.hkc.spacesurvivor.planetdefense)
[![AI](https://img.shields.io/badge/Code%20%26%20Art-AI--generated-8A2BE2)](#ai-workflow)
[![Source](https://img.shields.io/badge/Source-Private-lightgrey)](#source-code)

[**Google Play**](https://play.google.com/store/apps/details?id=com.hkc.spacesurvivor.planetdefense) ·
[**Website**](https://earth-defender-3d.vercel.app) ·
[**Gameplay video**](#demo) ·
[**Privacy policy**](https://earth-defender-3d.vercel.app/privacy)

</div>

> 🤖 **AI disclosure:** all game code and original art in this project were generated with AI tools.
> I directed the design, wrote the specs, reviewed every change and tested every build on a real phone.

---

## Demo

<p align="center">
  <img src="media/screenshot-skill-combos.jpg" alt="Skill combos" width="23%" />
  <img src="media/screenshot-defeat-bosses.jpg" alt="Boss fight" width="23%" />
  <img src="media/screenshot-cosmic-slot.jpg" alt="Cosmic slot" width="23%" />
  <img src="media/screenshot-alien-swarm.jpg" alt="Alien swarm" width="23%" />
</p>

<!-- GIF slots: add media/gameplay.gif and media/boss.gif, then uncomment.
<p align="center">
  <img src="media/gameplay.gif" alt="Gameplay" width="300" />
  &nbsp;&nbsp;
  <img src="media/boss.gif" alt="Boss fight" width="300" />
</p>
-->

> 🎬 Full gameplay video: **[YouTube link — add here](#)**

---

## Try it

| Channel | Link | Notes |
|---|---|---|
| Google Play | [Space Survivor: Planet Defense](https://play.google.com/store/apps/details?id=com.hkc.spacesurvivor.planetdefense) | Android, current version 1.0.14 |
| Website | [earth-defender-3d.vercel.app](https://earth-defender-3d.vercel.app) | Support, privacy, terms, account deletion |
| APK / build download | **[Release link — add here](#)** | Optional |

---

## About the game

The player defends a living 3D planet from all sides. Enemies spawn outside the camera view and
close in. Each level-up offers a choice of weapons and passives. Pairing the right weapon with its
passive unlocks an **EVO** form, and **Limit Break** pushes it further. Each run lasts about
10 minutes and ends with a final boss.

### Features

- 🌍 **5 stages**, including a 4D *Tesseract* endless mode, each on its own planet and sky dome.
- 👾 **Wave director** with 10 normal enemy archetypes and timed spawn pacing.
- 💀 **6 boss archetypes** (Dreadnought, Void Worm, Solar Chairman and more) with telegraphed skills
  and selective arena locks.
- ⚔️ **8 weapon–passive–evolution pairs**, orbit satellites, EVO and Limit Break upgrades.
- 🛡️ **Planet equipment** with 10 quality tiers, fusion, supply crates with pity, and 18 permanent power-ups.
- ☁️ **Server-authoritative economy** on Unity Gaming Services.
- 📺 **Rewarded ads** with daily limits and a Google UMP consent flow.
- 🌐 **11 languages** in game: Vietnamese, English, Japanese, Traditional Chinese, Korean, German,
  French, Spanish, Brazilian Portuguese, Italian, Thai.

---

## Technical highlights

### 1. Server-authoritative economy
Rewards, crates, shop purchases and daily caps are checked on the server in a **Cloud Code C# module**.
The client never pushes its own currency or inventory. After sign-in, sign-out or an upgrade, the
client state is overwritten from the server state. The server also checks item ownership, slot
category, duplicate IDs and that a match is really active before paying out.

### 2. Version policy and force update
A version policy in Cloud Save tells old builds to update (optional or forced) or shows a
maintenance screen. Economy changes ship together with a new build code and a new Cloud Code deploy.

### 3. Curved-planet rendering
**33 custom shaders** (URP, HLSL) bend terrain, water and waterfalls around the planet, and draw
atmosphere rims, ocean surfaces, nebula layers and a lensing black hole.

### 4. Modular code
The game logic is split into **11 assemblies** (`.asmdef`): core data, events and stats; combat,
pooling and wave director simulation; meta progression; UI design system; and the economy server and
client. Hot paths use object pools to keep frame time steady on phones.

### 5. Testing and release
- **~133k lines of C#** in the game's own scripts.
- **512 automated EditMode tests** cover combat, bosses, waves, economy rules, UI layout and more.
- Every change is gated on a 0-error recompile and its targeted tests.
- Every release build is tested on a real Android phone before Google Play upload.

---

## AI workflow

The whole project was built with AI coding agents.

| Step | Who |
|---|---|
| Game design, specs, acceptance criteria | Me |
| Planning and task breakdown | Claude Opus (planner agent via Kiro) |
| Code changes | Claude agents (worker agents via Kiro) |
| 2D art, 3D models, icons | Gemini |
| Code review, device testing, release | Me |

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["Unity client"]
        UI[UI Design System]
        SIM[Simulation<br/>Combat · Pooling · Wave Director]
        CORE[Core<br/>Data · Events · Stats]
        META[Meta<br/>Equipment · Shop · Power-ups]
        RND[Rendering<br/>URP + custom shaders]
        ADS[AdMob + UMP]
        ECOC[Economy client]
    end
    subgraph UGS["Unity Gaming Services"]
        AUTH[Authentication]
        CC[Cloud Code<br/>Economy module]
        CS[Cloud Save<br/>state · version policy]
    end
    UI --> SIM & META
    SIM --> CORE
    META --> ECOC
    ECOC --> AUTH & CC
    CC --> CS
```

---

## Tech stack

| Area | Tools |
|---|---|
| Engine | Unity 6 (6000.6), URP, Input System |
| Language | C# |
| Rendering | HLSL / ShaderLab, particle VFX |
| Backend | Unity Gaming Services: Authentication, Cloud Code (C#), Cloud Save |
| Monetization | Google AdMob rewarded ads, Google UMP consent |
| Testing | Unity Test Framework (NUnit) |
| Release | Google Play Console, signed AAB |
| Website | Next.js on Vercel |

---

## Source code

> 🔒 **The source code and original assets of this game are private.**
> This repository is a public showcase only. It contains no game code or game assets.
> I am happy to walk through the code or give a live demo during an interview —
> contact me through the links on my CV or GitHub profile.

---

<div align="center">

© 2026 Huynh Kim Cuong (HKC Studio). All rights reserved.
"Space Survivor: Planet Defense" and its art, sounds and code are not licensed for reuse.

</div>
