# MSS:84 — Overview

![MSS:84 main battlefield view](/images/overview/main-ui.png)  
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

![Terrain & elevation tools](/images/map/terrain-tools.png)  
*Terrain, elevation, and cover tools in the left-hand “Map” panel.*

Design and customize your battlefields:

- Paint **terrain types** on each hex.
- Adjust **elevation** for hills, ridges, and valleys.
- Mark **cover** (light/medium/heavy).
- Place **structures** such as buildings or walls.
- Load **preset maps** for fast setup.

Maps are stored as JSON and can be exported/imported for reuse.

---

### 🔶 Mech Tokens & Record Sheets

![Mech tokens and sheet side-by-side](/images/mechs/add-mech-panel.png)  
*Mech tokens on the map with a digital record sheet open.*

Manage your forces directly in the app:

- Add mechs manually or import full lances from JSON / TRS:80.
- Each token has model, pilot, team color, facing, and firing arc.
- Double-click a token to open its **record sheet**:
  - Armor & internal structure  
  - Weapons & ammo  
  - Heat & sinks  
  - Crit tracking  

It’s the classic sheet experience, now inside the app.

---

### 🔶 Tactical Tools (LOS, Range, GATOR)

![Line-of-sight and range overlay](/images/combat/los-lines.png)  
*Line-of-sight and range tools assisting shot placement.*

Tools included:

- **LOS rays** checked against terrain and structures  
- **Range measuring**  
- **Dice roller**  
- **GATOR console** for:
  - To-hit  
  - Location rolls  
  - Critical checks  
  - Missile cluster resolution  

GATOR handles the math; you keep the strategy.

---

### 🔶 Online Play (Firebase Uplink)

![Uplink and Transmit controls](/images/uplink/transmit-button.png)  
*Uplink panel with room code and transmit button.*

Play remotely:

- Both players join with the same **room code**
- Hit **Transmit** to sync full game state  
- Coordinate via Discord/voice chat

It’s intentionally snapshot-based — avoiding messy simultaneous edits.

---

### 🔶 Autosave & Offline Use

![Autosave and offline indicator](/images/uplink/status-pill.png)  
*Local autosave and offline-ready indicator.*

MSS:84 protects your game:

- Full autosave to LocalStorage  
- Offline-capable via Service Worker  
- Export or import game state as JSON  
- Export map as an image  

Close the tab — come back later exactly where you left off.

---

## Where MSS:84 Fits in the Suite

- **TRS:80** – mech builder & record sheet generator  
- **MSS:84** – playable battlefield engine  

TRS:80 exports → MSS:84 imports → Ready to fight.

---

## What’s Next in the Wiki

From here, you can dive deeper into:

- **[[Getting Started]]** – first launch, basic controls, quick game setup  
- **[[Map Editor and Presets]]** – terrain, elevation, cover, structures, and presets  
- **[[Unit Management]]** – adding units, teams, imports, record sheets  
- **[[Combat Systems and GATOR]]** – GATOR, damage tracking, heat, crits  
- **[[Flechs Sheets Integration]]** – optional embedded record sheets  
- **[[Networking and Uplink]]** – room setup, transmit etiquette, sync patterns  
- **[[MSS:84 — Quick Reference Cheat Sheet]]** – control & hotkey summary  
- **[[Credits and Licensing]]** – licensing, thanks, and contributions  

Choose what you want to do next: **build a map**, **add mechs**, or **start a battle.**
