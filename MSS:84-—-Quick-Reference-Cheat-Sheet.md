# MSS:84 — Quick Reference Cheat Sheet
*A fast, no-nonsense guide for running games in MSS:84.*

---

# 🔶 Basic Controls

### Move the Map
- **Pan:** Click + drag (desktop) / drag (touch)
- **Zoom:** Mouse wheel / pinch / on-screen zoom controls
- **Measure Range:** Use the built-in range / measurement tool (if enabled in the UI)

### Interact with Units
- **Select Unit:** Click/tap the token  
- **Move Unit:** Drag the token to a new hex  
- **Change Facing:** Use the on-screen rotate controls on the token or in the unit panel (depending on your build)  
- **Open Record Sheet:** Double-click / tap the unit, or open from the Mech/Unit roster  
- **Remove Unit:** Use the delete/remove control (trash icon or unit panel option)

---

# 🔶 Adding Units

### Add Mech Manually
1. Open the **MECH** panel  
2. Find **Add Mech**  
3. Enter:
   - Mech model/code (e.g., `GRF-1N`, `Atlas`, etc.)
   - Pilot name (optional)
   - Team / color
4. Click **Add**

### Import from TRS:80
1. In **TRS:80**, export your lance as a `.json` file  
2. In **MSS:84**, open the **MECH** panel  
3. Click **Import Lance**  
4. Select the exported file  

This auto-fills:
- Armor & internal structure  
- Pilot name and skills  
- Weapons & ammo  
- Heat sinks and movement values  

---

# 🔶 Map Editing

### Open Map Tools
- Click the **MAP** button in the top bar

### Paint Terrain
- In the Map panel, choose **Terrain**
- Select a terrain type (grass, water, urban, etc.)
- Click/drag on hexes to paint

### Set Elevation
- Choose the **Height/Elevation** tool
- Use the provided UI controls to:
  - Raise terrain
  - Lower terrain
  - Set specific height values

### Add Cover (Woods)
- Choose the **Cover/Woods** tool
- Click hexes to cycle between:
  - No cover
  - Light woods
  - Heavy woods  
  *(exact options may depend on your build)*

### Place Structures
- In the Map panel, open **Structures**
- Select a structure type (building, wall, turret, etc.)
- Click **Place**, then click on the map to drop it
- Use the structure controls to move, rotate, or delete

### Use Preset Maps
- In the Map panel, open **Presets / Map Presets**
- Click a preset name to load a full map layout  
  > **Note:** Loading a preset replaces the current map. Export first if you want to keep your work.

---

# 🔶 Digital Record Sheets

### Open a Sheet
- Double-click a unit on the map  
  **or** open via the Mech/Unit roster

### Track Damage
- Click armor boxes to mark armor loss  
- Once armor is gone, use internal boxes for structure

### Heat
- Adjust the heat track manually at the end of each turn  
- Use the built-in dice roller or GATOR for shutdown / ammo checks

### Ammo
- Use the ammo controls on the sheet to count down shots

### Crits
- Mark crit boxes when critical hits occur  
- Use the notes area for special effects or house rules

### Pilot
- Update Gunnery/Piloting if needed  
- Mark pilot injuries as they happen  

All sheet changes are **saved automatically** and included when you export or transmit game state.

---

# 🔶 GATOR Combat Console

### Open GATOR
- Open the **MECH** panel and select **GATOR** (Combat / Attack console)

### GATOR Workflow (High Level)
1. Select the attacker and target in your head or at the table  
2. In GATOR, set:
   - Pilot Gunnery
   - Attacker movement
   - Target movement modifier
   - Terrain/cover modifiers
   - Range band
3. Let GATOR calculate the final target number  
4. Roll the attack inside GATOR  
5. GATOR provides:
   - Hit or miss
   - Hit location
   - Cluster result (for missiles/shotguns where supported)
   - Crit chance

You then:
- Apply damage on the unit’s record sheet
- Mark crits, ammo use, and heat manually

---

# 🔶 Initiative & Quick Rolls

### Initiative
- Use the built-in dice roller (2d6) or any initiative helper included in your build
- Apply your tabletop initiative rules manually

### Other Rolls
Use the dice roller for:
- Piloting Skill Rolls (PSRs)
- Ammo explosion checks
- Consciousness checks
- Any generic 2d6 roll you need

---

# 🔶 Uplink (Online Play)

### Connect
1. Click **UPLINK** in the top bar  
2. Enter a **room code** (agreed with your opponent)  
3. Click **Connect** on both ends

### Transmit State
- When you’re ready to sync:
  - Click **Transmit**  
  - Your current battlefield, units, sheets, and structures are sent to everyone in the room

### When to Transmit (recommended pattern)
- After all movement is finished  
- After all attacks are resolved  
- After updating sheets for that phase  

A simple flow:

- Player 1 moves → **Transmit**  
- Player 2 moves → **Transmit**  
- Resolve combat → update sheets → **Transmit**

---

# 🔶 Scenario Export/Import

### Export
- Use the **Export / Save Map** control (top bar)
- This creates a `.json` scenario file that captures:
  - Terrain
  - Structures
  - Units
  - Record sheet states

### Import
- Use the **Import / Load Map** control
- Choose a previously exported scenario file
- MSS:84 restores the battlefield as it was

---

# 🔶 Fast Game Setup (60 Seconds)

1. Open **MAP** → load a **Preset** map  
2. Open **MECH** → **Import Lance** from TRS:80 (for each side)  
3. Drag units to their deployment zones  
4. Open **GATOR** and the relevant record sheets  
5. Start rolling dice

---

# 🔶 Quick Reminders

- Rotate and position units to match firing arcs before shooting  
- Mark armor, structure, and heat **as soon as it changes**  
- Use presets + exports to reuse maps and scenarios  
- Transmit often during online games to keep everyone synced  
- Export long campaigns as `.json` so you can resume later

---

*Approved for field distribution by ComStar Tactical Division.*

