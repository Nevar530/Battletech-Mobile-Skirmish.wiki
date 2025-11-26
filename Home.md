# MSS:84 — Overview

![MSS:84 main battlefield view](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/overview/main-ui.png)  
*Example MSS:84 battlefield with mechs deployed on a hex map.*

**MSS:84 (Mobile Skirmish System)** is a browser-based hex-grid battlefield for playing BattleTech-style engagements on a digital table.  
Open it in Chrome/Firefox/Edge, load a map, drop your mechs, and play — no install, no login, and it even runs offline after the first load.

Think of it as a **virtual map sheet + tokens + record sheets + online sync** all rolled into one.

---

## At a Glance

- **Platform:** Web browser (desktop & tablet), offline-capable  
- **Use case:** Skirmish battles, campaign games, remote play  
- **Core loop:**  
  1. Build or load a hex map  
  2. Add mechs (manually, from TRS:80, or JSON)  
  3. Move, shoot, and track damage/heat  
  4. (Optional) Sync with a friend via Firebase “Uplink”

---

## What MSS:84 Does

MSS:84 recreates the feel of a classic BattleTech tabletop:

- A **multi-layer hex grid** for terrain, elevation, cover, and structures.  
- **Tokens** for each unit with facing, firing arcs, and status.  
- **Digital record sheets** to track armor, structure, ammo, heat, and crits.  
- Optional **online sync** so two players can share the same battlefield from different machines.

You still make the tactical decisions and follow the tabletop rules — MSS:84 just removes the bookkeeping pain.

---

## Key Features

### 🔶 Hex Map Editor

![Terrain & elevation tools](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/map/terrain-tools.png)  
*Terrain, elevation, and cover tools in the left-hand “Map” panel.*

Design and customize your battlefields:

- Paint **terrain types** (grass, water, urban, etc.)  
- Adjust **elevation levels**  
- Mark **cover** (woods: light/medium/heavy)  
- Place **structures** like buildings, walls, and fortifications  
- Load **preset maps** for fast setup  

Maps can be exported, imported, reused, and shared.

---

### 🔶 Mech Tokens & Record Sheets

![Mech tokens and sheet side-by-side](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/mech/add-mech-panel.png)  
*Mech tokens on the map with a digital record sheet open.*

Manage your forces:

- Add mechs manually or import via JSON / TRS:80  
- Tokens include:
  - Model & pilot name  
  - Team color (Alpha, Bravo, Clan, Merc)  
  - Facing & firing arc  
- Double-click to open **digital record sheets** for:
  - Armor & internals  
  - Weapons & ammo  
  - Heat & heat sinks  
  - Critical hits and notes  

---

### 🔶 Tactical Tools (LOS, Range, GATOR)

![Line-of-sight and range overlay](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/combat/los-lines.png)  
*Line-of-sight and range tools helping line up a shot.*

Includes:

- Line-of-sight visualization  
- Range measuring & overlays  
- Dice roller  
- **GATOR console** for:
  - To-hit  
  - Location rolls  
  - Critical checks  
  - Missile clustering  

---

### 🔶 Online Play (Firebase Uplink)

![Uplink and Transmit controls](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/uplink/transmit-button.png)  
*Uplink panel with room code and Transmit button.*

Play remotely:

- Join a room code  
- Press **Transmit** to sync your full game state  
- Communicate via Discord/voice  
- Snapshot-style sync keeps turns clean and conflict-free  

---

### 🔶 Autosave & Offline Use

![Autosave and offline indicator](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/uplink/status-pill.png)  
*Indicator showing autosave and offline-ready status.*

- Autosaves on nearly every action  
- Offline-capable after first load  
- Export/import whole scenarios  
- Capture maps as images  

---

## Where MSS:84 Fits in the Suite

MSS:84 works alongside:

- **TRS:80** — lance builder & sheet generator  
- **MSS:84** — tactical skirmish engine  

Build in TRS:80 → Fight in MSS:84.

---

## What’s Next in the Wiki

- **[[Getting Started]]**  
- **[[Map Editor and Presets]]**  
- **[[Unit Management]]**  
- **[[Combat Systems and GATOR]]**  
- **[[Flechs Sheets Integration]]**  
- **[[Networking and Uplink]]**  
- **[[MSS:84 — Quick Reference Cheat Sheet]]**  
- **[[Credits and Licensing]]**

Pick what you want to do next: build a map, drop some mechs, or jump right into combat.
