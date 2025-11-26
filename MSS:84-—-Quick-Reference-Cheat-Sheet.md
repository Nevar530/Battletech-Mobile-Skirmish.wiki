# MSS:84 — Quick Reference Cheat Sheet

![Cheat sheet overview](images/wiki/cheatsheet-overview.png)  
*Keep this page open on a second screen while you play.*

This page is the **“just play the game”** reference.  
No deep explanations, just **what to click** and **which keys to hit**.

---

## 1. Core UI & Navigation

![Map navigation](images/wiki/cheatsheet-nav.png)

**Pan Map**

- **Middle-mouse drag** – pan  
- **Space + Left-drag** – pan (one-handed WASD style)  
- **Arrow keys** – nudge the view

**Zoom**

- **Mouse Wheel** – zoom in/out  
- **– / + / =** – zoom via keyboard  
- **Touch** – pinch to zoom

**Re-center**

- **0 (zero)** – snap camera back to the map origin  
  *(Great if you’ve scrolled into deep space.)*

**Fullscreen**

- **F** – toggle fullscreen on/off  
  *(Immersive mode, especially good on laptops.)*

**Undo / Redo**

- **Ctrl + Z** – undo last terrain/unit edit  
- **Ctrl + Y** – redo  
- Top bar **Undo / Redo** icons do the same.

**Panels**

- **🛰️ Map** (top bar) – toggle **left Terrain Tools** panel  
- **🛠️ Mech** (top bar) – toggle **right Mechs & Utilities** panel  
- Hide both to maximize map, reopen as needed.

---

## 2. Map Editing (Terrain, Height, Cover, Structures)

![Terrain tools & quick paint](images/wiki/cheatsheet-terrain.png)

### Quick Tools (Terrain / Height / Cover)

Choose a mode under **Quick Tools**, then:

- **Left-click hex** – apply that mode  
  - In Height mode: raise height (+1 each click)  
  - In Terrain mode: cycle terrain type  
  - In Cover mode: increase cover level
- **Right-click** – reverse / secondary action  
  - Often lower height, or cycle backwards

**Modifier clicks (fast edits):**

- **Ctrl + Left-click** – quick **Cover** toggle  
- **Ctrl + Right-click** – **Clear** hex to default

### Quick Paint (Fixed Values)

In **Quick Paint**:

1. Choose **Terrain type**, **Height**, **Cover**.
2. Click **Paint**.
3. Click or **drag** on the map to stamp those exact values.

**Alt + Click** on a hex → **eyedropper** its settings (terrain/height/cover) for reuse.

### Clear & Fill

- **Clear button (Quick Paint)**  
  - Sets paint values to Grass / Height 0 / No cover  
  - Lets you “paint back” to a clean state.
- **Clear Map (Grid Settings)**  
  - Nukes the entire map back to a blank flat grid.
- **Fill map with…**  
  - Drop-down + **Fill** – change **terrain type** across entire map  
  - Heights and cover stay unchanged.

### Structures

![Structures placement](images/wiki/cheatsheet-structures.png)

In **Structures** section:

1. Pick a **Type** (e.g., Building, Wall).  
2. Pick a **Structure** variant.  
3. Click **Place**, then click a hex to drop it.

While a structure is selected:

- **Q / E** – rotate 60° left / right  
- Or use the **rotate buttons** in the UI

To delete:

- Select the structure, then click **🗑** (trash),  
  or click trash then the structure you want gone.

Toggle between **Select/Move** and **Place** mode—only one is active at a time.

### Grid Settings

- Set **Columns / Rows / Hex size**.
- Click **Regenerate Grid** → new blank grid of that size.  
  ⚠ This wipes your current map; use Presets if you just want a known layout.

### Labels Overlay

The map auto-shows:

- **Height numbers** (e.g., `2` on a level-2 hill)  
- **Cover shorthand** (e.g., `L1`, `M2`, `H3`)  

These are automatic helpers while you edit and play.

---

## 3. Mechs & Tokens

![Mech tokens & roster](images/wiki/cheatsheet-mechs.png)

### Add / Import

- **Add Mech** (right panel):
  - Enter **Mech** (name/model), **Pilot** (optional), pick **Team**.
  - Click **Add Mech** → token appears on map.
- **Import** (Mech Roster):
  - Load a **TRS:80 JSON** or saved force JSON to add multiple units at once.

### Select / Move / Rotate

- **Click** mech token – select (ring highlight).
- **Drag** token – move to new hex.
- **Q / E** – rotate 60° left / right (change facing).
- On touch – tap on-map rotate **⟲ / ⟳** buttons.

### Size, Team, Name, Delete

- **+ / –** (with unit selected) – scale token up/down slightly.
- **[ / ]** – cycle **team color** for selected unit.
- **Enter** – rename selected unit (or double-click the name label).
- **Delete** – remove selected unit (with confirmation).  
  *(This wipes its in-app data; re-import if you regret it.)*

---

## 4. Initiative, Dice, and GATOR

![Initiative & GATOR](images/wiki/cheatsheet-gator.png)

### Initiative

In **Initiative** section (right panel):

- **Roll All** – rolls initiative (2d6) for all mechs,  
  and shows the number under each token.
- **Next ▶** – cycles through order; current unit’s badge glows/highlights.
- **Clear** – remove all initiative values/badges.

### Dice Roller

- Click **2d6** – quick generic roll, result shown in the panel.  
  Good for PSRs, random tables, etc.

### GATOR Console (Combat Calculator)

- Click **Open GATOR** – main combat helper.

**To-Hit Tab**

- Fill **Gunnery**, **Attacker movement**, **Heat**.  
- Set **Target movement/TMM**, **Target state** (prone/partial cover).  
- Choose **Range** bracket, **woods between**, **woods in target hex**.  
- Use **Other mods** for scenario/night/etc.

GATOR shows:

- **Target Number (TN)**  
- **Chance to hit**  
- **Roll 2d6** – returns success/fail and the roll.

**Damage Tab**

- **Location (Front / Rear)** – rolls hit location on body.
- **Critical Check** – rolls for number of crits.
- **Missile Cluster** – set launcher size + mods (Artemis, Streak, etc.),  
  then **Cluster Roll** to see how many missiles hit.

Close with the **X** on the GATOR panel.

---

## 5. Record Sheets & Flechs

![Record sheet panel](images/wiki/cheatsheet-sheet.png)

### Integrated Record Sheets

- **Double-click** a mech token → open its sheet.
- Update:
  - **Armor / Internals** – adjust current values as damage is applied.
  - **Heat** – set current heat each turn.
  - **Ammo** – decrement as you fire.
  - **Crits** – mark affected slots/equipment.
  - **Pilot info** – name, gunnery, piloting, notes.

Sheets:

- **Auto-save** after any change.
- Close by sliding them away (panel X) and reopen as needed.
- **Sync over Uplink** when you **Transmit**.

### Flechs Sheets Dock (Optional)

- In **Flechs Sheets** section (right panel):
  - **P1** – open Flechs dock on left.
  - **P2** – open Flechs dock on right.
- If the panel is **blank**, click **Open** to launch Flechs in a new tab.
- Use Flechs to browse full-style record sheets.  

Remember: **Flechs is not synced** to MSS:84’s internal sheets—you must mirror changes manually if you use it.

---

## 6. Combat Flow in Practice

![Combat loop](images/wiki/cheatsheet-flow.png)

A typical shooting step:

1. **Move & rotate** your mechs (drag, Q/E).  
2. **Toggle LOS** with **L** to confirm visibility.  
3. **Measure range** with the ruler icon or right-drag between units.  
4. Open **GATOR → To-Hit**, enter mods, get TN & chance.  
5. **Roll 2d6** in GATOR.  
6. If hit, switch to **Damage** tab:
   - Roll **Location (Front/Rear)**.  
   - Roll **Critical Check** if needed.  
   - Roll **Cluster** for missiles.
7. **Open target’s sheet** and:
   - Reduce armor / internals  
   - Mark crits  
   - Adjust heat / ammo
8. Repeat for other attacks.  
9. Use **Initiative → Next ▶** to track which unit acts.  
10. At turn end, **Transmit** if playing online.

---

## 7. Keyboard Shortcut Summary

![Keyboard quick reference](images/wiki/cheatsheet-keys.png)

**Navigation**

- Arrow Keys – pan map  
- Mouse Wheel – zoom  
- `-` / `+` / `=` – zoom out / in  
- `0` – re-center view  
- `F` – fullscreen  

**Editing / State**

- `Ctrl + Z` – Undo  
- `Ctrl + Y` – Redo  
- `Ctrl + E` – Export game (JSON)  
- `Ctrl + I` – Import game (JSON)

**Combat / View**

- `L` – toggle Line of Sight  

**Units**

- `Q` / `E` – rotate selected unit 60° CCW / CW  
- `[` / `]` – change selected unit’s **team color**  
- `+` / `-` – scale selected unit’s token  
- `Enter` – rename selected unit (or confirm text)  
- `Delete` – remove selected unit

**Mech Adding**

- `N` – in some builds, focuses **Add Mech**; if it doesn’t in your version, use the right panel button instead.

**Misc**

- `Esc` – may close some modals/overlays (use X buttons if not)

---

## 8. In-App Help

Whenever you forget something:

- Click the **? (Help)** icon on the top bar.  
- A compact version of this cheat sheet pops up in-app.

Use this page to get comfortable, then let the tools fade into the background while you focus on what really matters: **heat, armor, and center torso hits.**

➡ Back to: **[[Overview]]**
