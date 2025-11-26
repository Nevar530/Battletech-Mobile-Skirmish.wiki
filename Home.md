# MSS:84 — Overview

![MSS:84 main battlefield view](images/wiki/overview-main-ui.png)  
*Example MSS:84 battlefield with mechs deployed on a hex map.*

**MSS:84 (Mobile Skirmish System)** is a browser-based hex-grid battlefield for playing BattleTech-style engagements on a digital table.  
Open it in Chrome/Firefox/Edge, load a map, drop your mechs, and play — no install, no login, and it even runs offline after the first load. :contentReference[oaicite:0]{index=0}

Think of it as a **virtual map sheet + tokens + record sheets + online sync** all rolled into one.

---

## At a Glance

- **Platform:** Web browser (desktop & tablet), offline-capable :contentReference[oaicite:1]{index=1}  
- **Use case:** Skirmish battles, campaign games, remote play
- **Core loop:**  
  1. Build or load a hex map  
  2. Add mechs (manually, from TRS:80, or JSON)  
  3. Move, shoot, and track damage/heat  
  4. (Optional) Sync with a friend via Firebase “Uplink”

---

## What MSS:84 Does

MSS:84 recreates the feel of a classic BattleTech tabletop:

- A **multi-layer hex grid** for terrain, elevation, cover, and structures. :contentReference[oaicite:2]{index=2}  
- **Tokens** for each unit with facing, firing arcs, and status. :contentReference[oaicite:3]{index=3}  
- **Digital record sheets** to track armor, structure, ammo, heat, and crits. :contentReference[oaicite:4]{index=4}  
- Optional **online sync** so two players can share the same battlefield from different machines. :contentReference[oaicite:5]{index=5}  

You still make the tactical decisions and follow the tabletop rules — MSS:84 just removes the bookkeeping pain.

---

## Key Features

### 🔶 Hex Map Editor

![Terrain & elevation tools](images/wiki/overview-map-tools.png)  
*Terrain, elevation, and cover tools in the left-hand “Map” panel.*

Design and customize your battlefields:

- Paint **terrain types** (grass, water, urban, etc.) on each hex.
- Adjust **elevation levels** to create hills, ridges, and valleys.
- Mark **cover** (e.g., woods) for light/medium/heavy protection.
- Place **structures** like buildings, walls, or custom set pieces.
- Load **preset maps** for instant, ready-to-play layouts. :contentReference[oaicite:6]{index=6}  

Maps are stored as JSON and can be exported/imported or reused in future games. :contentReference[oaicite:7]{index=7}  

---

### 🔶 Mech Tokens & Record Sheets

![Mech tokens and sheet side-by-side](images/wiki/overview-mech-and-sheet.png)  
*Mech tokens on the map with a digital record sheet open.*

Manage your forces directly in the app:

- Add mechs **manually** or import full lances from JSON or TRS:80 exports. :contentReference[oaicite:8]{index=8}  
- Each mech token carries:
  - Model and pilot info  
  - Team color (Alpha, Bravo, Clan, Merc)  
  - Facing and firing arc overlay
- Double-click a token to open its **integrated record sheet**, where you track:
  - Armor & internal structure  
  - Weapons & ammo  
  - Heat & heat sinks  
  - Critical hits and notes :contentReference[oaicite:9]{index=9}  

It’s the classic record-sheet experience, just glued directly to your digital map.

---

### 🔶 Tactical Tools (LOS, Range, GATOR)

![Line-of-sight and range overlay](images/wiki/overview-los-range.png)  
*Line-of-sight and range tools helping line up a shot.*

MSS:84 gives you digital helpers without playing the game for you:

- **Line-of-Sight rays** to quickly confirm visibility between units, considering elevation and structures. :contentReference[oaicite:10]{index=10}  
- **Range overlays / measuring tools** to count hexes between attacker and target. :contentReference[oaicite:11]{index=11}  
- **Dice roller** for quick 2d6 checks.
- The **GATOR console** for:
  - To-hit calculation (Gunnery, movement, range, woods, cover, etc.)  
  - Hit location rolls (front/rear)  
  - Critical checks  
  - Missile cluster resolution (LRM/SRM with modifiers)   

You keep control of the rules; GATOR just handles the math transparently.

---

### 🔶 Online Play (Firebase Uplink)

![Uplink and Transmit controls](images/wiki/overview-uplink.png)  
*Uplink panel with room code, player name, and Transmit button.*

Play remotely with a friend:

- Both players join the same **room code** via the **Uplink** panel.
- Press **Transmit** to send your entire game state (map, units, sheets) to everyone in the room. :contentReference[oaicite:13]{index=13}  
- Use Discord/voice chat alongside MSS:84 for talking through moves.

It’s not “live cursor sharing” — you transmit snapshots at logical moments (end of movement, end of shooting) so everyone stays in sync without stepping on each other’s turns. :contentReference[oaicite:14]{index=14}  

---

### 🔶 Autosave & Offline Use

![Autosave and offline indicator](images/wiki/overview-offline.png)  
*Indicator showing local autosave and offline-ready status.*

MSS:84 is built to **never lose a game because a window closed**:

- Your current battle is **autosaved** to LocalStorage on almost every change. :contentReference[oaicite:15]{index=15}  
- A **service worker** caches the app so you can reload and play without a network connection after the first visit. :contentReference[oaicite:16]{index=16}  
- You can:
  - Export the entire scenario as a JSON file
  - Import that file on another device
  - Capture the map as an image for reports or “after-action” screenshots :contentReference[oaicite:17]{index=17}  

Close the tab, come back later — your battlefield is exactly where you left it.

---

## Where MSS:84 Fits in the Suite

MSS:84 is part of the **Battletech Digital Suite**, alongside:

- **TRS:80** – mech builder / record sheet generator  
- **MSS:84** – tactical skirmish engine (this app)   

TRS:80 exports lances as JSON; MSS:84 imports them and puts those mechs on the battlefield. Together, they cover everything from list-building to final salvo.

---

## What’s Next in the Wiki

From here, you can dive deeper into:

- **[[Getting Started]]** – first launch, basic controls, quick game setup  
- **[[Map Editor and Presets]]** – terrain, elevation, cover, structures, and presets  
- **[[Unit Management]]** – adding units, teams, imports, record sheets  
- **[[Combat Systems and GATOR]]** – GATOR, damage tracking, heat, crits  
- **[[Flechs Sheets Integration]]** – optional embedded record sheets  
- **[[Networking and Uplink]]** – room setup, transmit etiquette, sync patterns  
- **[[MSS:84 — Quick Reference Cheat Sheet]]** – compact control and hotkey reference  
- **[[Credits and Licensing]]** – how the project is licensed and how to help  


Pick the section that matches what you want to do right now: **build a map**, **drop some mechs**, or **jump straight into a fight.**
