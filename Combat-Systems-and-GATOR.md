# Combat Systems and GATOR

![Movement and combat overview](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/combat/overview.png)  
*Units maneuvering on the map, with LOS and GATOR in use.*

Once your units are on the field, MSS:84 gives you tools to **move**, **aim**, **measure**, and **resolve fire**—while you still run the BattleTech rules.  
This page focuses on three pillars:

- Movement & facing
- Line of Sight & measurement
- The GATOR console for attack resolution

Detailed sheet behavior lives on: **[[Digital Record Sheets]]**

---

## 1. Movement and Facing

![Dragging and rotating a mech](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/combat/arc-facings.png)  
*Drag to move; Q/E or on-screen buttons to rotate.*

MSS:84 does **not** enforce movement rules or MP costs. You move units as you would miniatures on a physical map.

**To move a unit:**

1. Click its token to select it (ring highlight appears).
2. Click and drag the token to the destination hex.
3. Release to drop it.

You should count hexes as you go (or use the measuring tools) to apply the correct Target Movement Modifier using tabletop rules.

### Rotating Facing

Facing is important for front/side/rear arcs.

- Select the unit.
- Press **Q** → rotate 60° **left**  
- Press **E** → rotate 60° **right**

On touch or if you prefer the UI:

- Use the small **⟲ / ⟳** rotate buttons that appear near the selected token.

The token’s arc/arrow shows the front firing arc so you can clearly see where weapons can fire and where rear shots apply.

---

## 2. Line of Sight (LoS)

![Line of sight between two mechs](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/combat/los-lines.png)  
*LoS ray showing a clear shot vs blocked shot.*

The LoS tool is one of MSS:84’s standout features.

**Toggle LoS mode:**

- Click the **eye icon** in the top bar  
- Or press **L** on the keyboard

With LoS mode enabled:

- The app draws **line-of-sight rays** between units.
- Hover/select your attacker and target to see if the path is clear.
- Elevation and structure height are taken into account:
  - Hills and buildings can block LoS if taller than the line between units.
  - Blocked lines will show as missing or “failed” paths; clear lines draw fully.

Remember: **Cover (woods, etc.) usually doesn’t block LoS** in BattleTech, but it adds modifiers.  
You still apply those modifiers through GATOR or your own calculations.

Use LoS to quickly verify “Can I see them?” before committing to a shot.

---

## 3. Measuring Range

![Measuring distance with the ruler tool](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/combat/measure-mode.png)  
*Using the rangefinder to count hexes between units.*

MSS:84 gives you flexible tools to measure distances in hexes.

### A. Measure Mode (Rangefinder Icon)

1. Click the **ruler / rangefinder icon** on the top bar.
2. Click on the map and **drag** to another hex.
3. A line appears with the **hex distance** between the two points.

Use this for:

- Checking weapon ranges
- Verifying charge/physical ranges
- Measuring between arbitrary terrain features

### B. Quick Unit-to-Unit Measure

Even without Measure mode:

- **Right-click and drag** from one unit to another.
- A temporary line appears showing the distance between them.

Once you know the distance (e.g., 7 hexes), you can determine if that’s:

- Short / Medium / Long / Extreme range for the weapon
- The correct bracket to select in GATOR

---

## 4. GATOR Overview

![GATOR To-Hit tab](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/gator/to-hit.png)  
*The GATOR console in To-Hit mode.*

**GATOR** (Gunnery / Attacker / Target / Obstacles / Result) is the combat calculator built into MSS:84.

Open it via:

- The **Open GATOR** button in the Mech panel, or  
- Any shortcut you’ve wired in your layout

GATOR appears as a central overlay with **two tabs**:

- **To-Hit** – builds your target number and can roll 2d6
- **Damage** – handles hit locations, crit checks, and missile clustering

GATOR is **transparent math**, not automation:

- It doesn’t change the map or sheets directly.
- You still apply all results to the unit’s record sheet.

---

## 5. To-Hit Tab – Building the Shot

![To-Hit fields](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/gator/damage.png)

On the **To-Hit** tab, you plug in all the usual BattleTech factors.

### Attacker Section

Set:

- **Gunnery skill**  
- Attacker **movement** (Stationary / Walk / Run / Jump)  
- **Heat modifier** (if firing while overheated)

These add base and movement/heat modifiers to the TN.

### Target Section

Choose:

- How far the target moved:
  - Either select a **hexes moved** preset → GATOR auto-calculates TMM  
  - Or directly input the **Target Movement Modifier**
- Target **state**:
  - Prone  
  - Partial cover  
  - Etc.

### Range & Terrain Section

Set:

- **Range bracket** – Short / Medium / Long / Extreme (adds range mod)
- **Intervening woods** – number of woods hexes between attacker and target
- **Woods in target hex** – e.g., Heavy woods in target hex = +2

### Other Modifiers

Misc options such as:

- **Indirect Fire** toggle (+1)
- A generic **“Other Mod”** field for night, weather, scenario rules, etc.
- PSR helper checkbox (mainly for physical attacks or piloting rolls)

### Result & Rolling

At the bottom:

- GATOR shows the **Target Number (TN)**.
- It also displays the **probability of success** on 2d6.
- Click **Roll 2d6** to roll:

  - If the roll ≥ TN → **Hit** (often highlighted in green)
  - If the roll < TN → **Miss** (often highlighted in red)

After you confirm a hit, switch to the **Damage** tab.

---

## 6. Damage Tab – Location, Crits, and Missiles

![Damage / Hit Resolution tab](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/gator/missiles.png)  
*Hit location, crits, and missile clustering all in one place.*

The **Damage** tab guides you through what happens after a hit.

### Hit Location (Front/Rear)

Choose:

- **Location (Front)** – standard front arc hit
- **Location (Rear)** – rear attacks

Clicking one:

- Rolls 2d6
- Outputs a location (e.g., “9 → Left Leg”)

You then apply that damage to that location on the target’s sheet.

### Critical Check

If a crit is possible (internal damage, ammo explosion, special weapon):

- Click **Critical Check**.
- GATOR rolls 2d6 and reports:
  - No crit  
  - 1 crit  
  - 2 crits  
  - 3 crits

You decide which slots/equipment are hit (based on normal crit assignment) and mark those on the sheet.

### Missile Cluster Resolution

For missile weapons:

1. Enter **launcher size** (e.g., 15 for LRM-15).
2. Choose **type**:
   - LRM (1 damage per missile)
   - SRM (usually 2 damage per hit missile)
3. Configure any extras:
   - **Artemis IV** (+2 cluster mod)
   - Special ammo modifiers (+1, +2, etc.)
   - **Streak** (all missiles hit when to-hit succeeded)

Press **Cluster Roll**:

- GATOR rolls 2d6 (with mods).
- Outputs:
  - How many missiles hit
  - Resulting total damage

If **Streak** is on and the to-hit succeeded, it just reports **all missiles hit**.

Apply that damage to the appropriate locations (using location rolls for each group, per your usual rules).

---

## 7. Applying Results on Record Sheets

![Applying GATOR results to a sheet](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/sheets/armor-tab.png)  
*GATOR result on the right, record sheet on the left.*

GATOR tells you what happened. The **record sheets** store the consequences.

Typical flow:

1. Use GATOR To-Hit → determine if the attack hits.
2. Use Damage tab → get hit location, crits, missile hits.
3. **Open the target’s sheet** (double-click its token).
4. On the sheet:
   - Reduce **armor** and **internal structure** in the hit location.
   - Mark any **critical hits** in the crit/equipment section.
   - Reduce **ammo** for fired weapons.
   - Adjust **heat** based on weapons fired and sinks.
5. Repeat for all attacks in the phase.

All sheet changes:

- Are **autosaved** locally.
- Are included in **full game exports**.
- Will sync to other players via **[[Networking and Uplink]]** when you transmit.

For a full breakdown of the sheet layout and fields, see:  
➡️ **[[Digital Record Sheets]]**

---

## 8. Extra Combat Tips

- **Movement & TMM:** Use the distance you measured and your movement choice to set the target’s TMM in GATOR.
- **Physical Attacks:** You can still use GATOR for physicals—treat them like a special to-hit, then manually apply the correct damage and locations.
- **Pilot Hits & PSRs:** Track pilot injuries and PSR notes in the sheet’s pilot or notes section while using GATOR or the dice roller for actual PSR rolls.
- **Wrecks:** MSS:84 doesn’t auto-mark wrecks. You can leave a destroyed mech on the map as a “wreck” marker or delete it and just remember the hex is cluttered if your group wants that detail.

---

## 9. Putting It All Together

A typical attack sequence in MSS:84 looks like:

1. **Check LoS** with the eye icon or **L**.
2. **Measure range** with the ruler or quick right-drag.
3. Open **GATOR → To-Hit**, set all modifiers, and roll.
4. If hit, switch to **Damage** and:
   - Roll location  
   - Roll criticals  
   - Resolve missile clusters (if any)
5. **Update the target’s record sheet** with damage, crits, ammo, and heat.
6. Advance to the next unit using your **Initiative Tracker**.

Once you’re comfortable with GATOR and the combat loop, MSS:84 drastically cuts down on table lookups and manual arithmetic, letting you focus on tactics and story rather than math.

When you’re ready to dive deeper into sheets or external sheet options:  
➡️ **[[Digital Record Sheets]]** and **[[Flechs Sheets Integration]]**
