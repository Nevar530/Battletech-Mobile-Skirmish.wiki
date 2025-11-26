# Getting Started

![MSS:84 startup screen](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/wiki/getting-started-startup.png)  
*The MSS:84 interface on first load.*

MSS:84 launches instantly in any modern browser with no installation or login.  
This page walks you through your **first 5 minutes** using the app: loading the interface, adding units, making your first moves, and saving your scenario.

Use it as a quick onboarding guide before diving into the full feature pages.

---

# 1. Opening the App

Open MSS:84 in your browser:

- Chrome  
- Firefox  
- Edge  
- (Safari works, but Chrome/Firefox are recommended)

Once loaded the first time, the app can be used **fully offline** thanks to a built-in service worker.  
You’ll see the main hex map, left-side panels, and a top action bar.

---

# 2. The Interface at a Glance

![Interface callouts](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/wiki/getting-started-ui-callouts.png)

**Top Bar:**  
- Import / Export  
- Map Tools  
- Uplink (for online play)  
- Save / Load  
- Settings & Style toggles

**Left Sidebar Tabs:**  
- **MAP** — Terrain, elevation, cover, structures, presets  
- **MECH** — Add units manually or import lances  
- **SHEET** — View and adjust selected unit’s record sheet  
- **GATOR** — Combat calculations, dice rolls, clusters, crits

**Main Area:**  
- Hex grid battlefield (where units are placed and moved)

---

# 3. Starting a New Scenario

### Option A — Use a Preset Map
1. Open the **MAP** tab.  
2. Scroll to **Presets / Map Presets**.  
3. Click a preset to instantly load a ready-to-play battlefield.

You can always edit terrain or structures afterward.

---

### Option B — Build from Scratch
If you prefer to make your own map:

1. Click **MAP** in the sidebar.  
2. Use tools for:
   - **Terrain** (grass, water, urban, lava, etc.)  
   - **Elevation** (raise/lower terrain)  
   - **Cover** (woods/rough/obstacles)  
   - **Structures** (buildings, walls, etc.)

You can find full details in:  
**[[Map Editor and Presets]]**

---

# 4. Adding Units to the Map

![Adding a mech](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/wiki/getting-started-add-unit.png)

There are two ways to add mechs.

---

### A) Add Units Manually

1. Open the **MECH** tab.  
2. Click **Add Mech**.  
3. Enter:
   - Mech name/model  
   - Pilot name  
   - Team/Color  
4. Click **Add** to place it on the map.  
5. Drag it to your desired deployment hex.

Great for quick skirmishes or house rules.

---

### B) Import a Lance (JSON or TRS:80)

1. Open the **MECH** tab.  
2. Click **Import Lance**.  
3. Select a `.json` file exported from:
   - TRS:80  
   - Flechs  
   - MSS:84 itself  
4. All mechs appear instantly with:
   - Armor  
   - Internal structure  
   - Heat sinks  
   - Weapons  
   - Ammo  
   - Pilot skills  

Your force is now battle-ready.

More details here:  
**[[Unit Management]]**

---

# 5. Moving Units

![Dragging a mech](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/wiki/getting-started-move-unit.png)

Movement is simple — just drag your mech token onto any hex.

- You can reposition freely to match your tabletop rules.
- Facing can be adjusted using the rotate controls on the unit.

MSS:84 does not enforce movement legality; you play the game as written, and the app handles tracking/visualization.

---

# 6. Opening and Using Record Sheets

![Record sheet open](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/wiki/getting-started-sheet.png)

Every mech token has a **sheet** built in.

To open:
- Double-click a unit  
**or**  
- Select the unit → open **SHEET** tab

Record sheets track:
- Armor & internals  
- Heat  
- Ammo  
- Criticals  
- Pilot status  

These update instantly and autosave throughout your session.

Full details:  
**[[Digital Record Sheets]]**

---

# 7. Saving and Loading Games

MSS:84 saves your battlefield automatically in local storage.

You can also:

### **Export Scenario**
- Saves a full `.json` with everything:
  - Terrain  
  - Structures  
  - Units  
  - Record sheets  
  - Colors  
  - Positions  

### **Import Scenario**
- Opens any saved battle exactly as it was.

Great for campaigns or pausing mid-game.

---

# 8. Your First Combat Roll

![Opening GATOR](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/wiki/getting-started-gator.png)

Open **GATOR** in the sidebar.

1. Set Gunnery  
2. Add attacker/defender movement  
3. Add terrain modifiers  
4. Select range  
5. Press **ROLL**

GATOR outputs:
- Hit/Miss  
- Hit location  
- Cluster rolls  
- Crit confirmation rolls  

You apply all results to the mech’s sheet.

Combat details are in:  
**[[Combat Systems and GATOR]]**

---

# 9. Playing With a Friend (Online)

![Uplink](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/wiki/getting-started-uplink.png)

To sync two devices:

1. Click **UPLINK** (top bar).  
2. Enter a room code.  
3. Connect both devices.  
4. Press **Transmit** to send the full game state.

Use voice chat (Discord/phone) to coordinate turns.

More guidance:  
**[[Networking and Uplink]]**

---

# 10. Next Steps

Now that you know the basics, explore the deeper tools:

- Build custom battlefields → **[[Map Editor and Presets]]**  
- Manage forces and imports → **[[Unit Management]]**  
- Track damage and heat → **[[Digital Record Sheets]]**  
- Resolve combat smoothly → **[[Combat Systems and GATOR]]**  
- Play online → **[[Networking and Uplink]]**

If you want an instant refresher, jump to:  
**[[MSS:84 — Quick Reference Cheat Sheet]]**
