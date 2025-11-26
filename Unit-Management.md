# Unit Management

![Mech panel and roster](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/mechs/unit-panel-overview.png)  
*The Mechs & Utilities panel with units on the map and in the roster.*

With your battlefield ready, the next step is to add and manage your combat units.  
MSS:84 makes it easy to bring BattleMechs (and other units) onto the map, track who’s on which team, and keep initiative flowing smoothly.

All of this lives in the **Mechs & Utilities** panel on the **right side** of the screen.  
Click the **Mech** button on the top bar to open it.

The panel is organized into:

- **Add Mech**
- **Mech Roster**
- **Initiative Tracker**
- **Dice Roller**
- **GATOR shortcut**
- (Plus links to sheets / Flechs where available)

---

## 1. Adding Units Manually

![Add Mech fields](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/mechs/unit-add-mech.png)  
*The Add Mech form: mech, pilot, team.*

At the top of the panel is **Add Mech**, used to drop a single unit onto the map.

Fields:

- **Mech**  
  Type a model or name (e.g., `GRF-1N` or `Griffin 1N`).  
  If the model is recognized, MSS:84 will attach full record sheet data in the background.

- **Pilot**  
  Optional. Enter a pilot name or callsign for display.

- **Team**  
  Choose from **Alpha**, **Bravo**, **Clan**, **Merc**.  
  The team controls the **token ring color** and helps visually separate forces.

When you’re ready, click **Add Mech**:

- A new token appears on the map (usually near the center).
- Drag it to its starting hex.
- The token label shows the mech’s name/model.

If the mech was recognized from MSS:84’s internal data, its full stats (armor, weapons, ammo, etc.) are already stored and ready in its **digital record sheet**.

> **Tip:** You can rename a unit’s visible label (e.g., to “Griffin #1”) for easier identification. This is cosmetic and does not change the underlying stats.

---

## 2. Importing Forces from TRS:80 (Lance Import)

![TRS:80 import flow](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/mechs/unit-import-trs80.png)  
*Example: exporting a lance from TRS:80 and importing into MSS:84.*

MSS:84 integrates with **TRS:80**, the mech-building / lance management tool in the same suite.

Typical workflow:

1. In **TRS:80**, build your lance or company.
2. Export it as a **JSON** file.
3. In MSS:84, open the **Mech Roster** section.
4. Click **Import** and select that JSON.

MSS:84 will:

- Add **all mechs** from the file to the map.
- Populate their internal sheets with:
  - Model
  - Pilot skills
  - Armor & internal structure
  - Weapons & ammo
  - Heat sinks
- Assign **teams** if the JSON includes team designations (e.g., Alpha vs Bravo).

All imported units also show up in the **Mech Roster** list for quick selection.

After import, drag each mech to its desired deployment hex.

---

## 3. Mech Roster & Force Export

![Mech Roster list](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/mechs/unit-roster.png)  
*The Mech Roster showing all units in play.*

The **Mech Roster** is a scrollable list of all units currently in the game.

You can:

- **Click a unit in the list** to select/highlight it on the map.
- Quickly see which units are present and confirm team distribution.
- Use **Export** to save your current force to a JSON file.

### Roster Export / Import

- **Export** (from the roster) saves the **list of units** and their data.  
  Use this to:
  - Save an “army list”
  - Reuse the same force in another game
  - Share a force with another player

- **Import** loads units from a JSON file (from TRS:80, MSS:84, or a friend), adding them to the current battle.

> Note: This import/export only handles **unit data**, not the full map.  
> To save **everything** (map + units + state), use the **top bar JSON export**.

---

## 4. Removing Units

If a mech is destroyed or you no longer need it:

1. Click its token on the map to select it.
2. Press **Delete** on your keyboard (or use the delete tool/button if available).
3. Confirm the removal.

This:

- Removes the token from the map.
- Removes the entry from the roster.
- Deletes the associated record sheet data for that unit.

Be sure you really want it gone; this is meant to be a final “out of the game” action.

---

## 5. Teams & Token Colors

![Teams and colors](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/mechs/unit-teams.png)  
*Example teams: Alpha vs Bravo vs Clan vs Merc.*

Teams in MSS:84 are **visual and organizational**:

- Each team gets a **distinct color ring** on their tokens.
- The same color may show up in initiative or other UI spots, making “who’s who” clearer.
- The app does **not** enforce special rules per team — it’s all tabletop logic.

Common uses:

- 2-player: **Alpha vs Bravo**
- 3+ sides: use **Clan** and **Merc** as additional factions
- Narrative games: color groups by employer, house, or contract

If you need to change a unit’s team, the safest approach is:

- Remove the mech
- Re-add it with the updated team

(Or just agree at the table that a mech “counts” as a different side if you don’t care about ring colors.)

---

## 6. Initiative Tracking

![Initiative tracker](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/mechs/unit-initiative.png)  
*Initiative tools: Roll All, Next, Clear, and a turn-order list.*

The **Initiative** section helps you follow BattleTech’s turn order without paper.

Typical flow:

1. Add all mechs to the map.
2. In the Initiative panel, click **Roll All**:
   - Each unit gets a 2d6 initiative roll.
   - The list sorts into turn order (highest to lowest).
3. During the round:
   - Press **Next ▶** to advance through the sequence.
   - The “current” unit is highlighted in the list and on the map.
4. At round end:
   - Press **Clear** to reset rolls.
   - Click **Roll All** again for the new round.

The tracker is **purely a helper**:
- It does not move units for you.
- It does not lock anyone out.
- It just keeps who-goes-next obvious, especially with larger forces.

Use it if you like structured turn flow; ignore it if you prefer a looser style.

---

## 7. Dice Roller & GATOR Shortcut

![Dice roller and GATOR button](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/mechs/unit-dice-gator.png)

Just below Initiative you’ll find:

- A **2d6 Dice Roller**:
  - Click to roll 2d6.
  - Result is shown in a small output field.
  - Great for quick checks, random events, or anything not handled via GATOR.

- A shortcut to **open the GATOR console**:
  - Click **Open GATOR** to bring up the full combat calculator.
  - Use it for to-hit, hit-location, missile clustering, crits, and more.

GATOR is covered in detail on:  
➡️ **[[Combat Systems and GATOR]]**

---

## 8. Digital Record Sheets (Per-Unit)

![Token and sheet side by side](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/mechs/unit-token-sheet.png)  
*Double-clicking a token opens its sheet.*

Every mech on the map has an attached **digital record sheet**.

To open a sheet:

- **Double-click the mech’s token** on the map  
  *(or use any equivalent sheet-open shortcut you’ve configured)*

The sheet appears as a panel (typically on the left), showing:

- Unit name, variant, tonnage, etc.
- **Armor & internal structure** per location
- **Weapons & ammo**
- **Heat & heat sinks**
- **Critical slots and system statuses**
- **Pilot info** (name, callsign, faction, gunnery, piloting, notes)

As you mark off armor, internals, ammo, and heat:

- Changes are **autosaved** in your browser.
- They’re included if you **export** the game state.
- They can sync to your opponent when using **Networking and Uplink**.

For a deeper dive into how sheets work (including Flechs integration):

- **[[Digital Record Sheets]]**
- **[[Flechs Sheets Integration]]**

---

## 9. Typical Unit Setup Workflow

1. Build your lance in **TRS:80** (optional but recommended).
2. Export it as JSON.
3. In MSS:84:
   - Import via **Mech Roster → Import**
   - Drag units to their start positions.
4. Assign teams via the Add Mech / TRS:80 data.
5. Use **Initiative** to roll turn order.
6. Use **Dice Roller** & **GATOR** during combat.
7. Track damage and heat in each unit’s **sheet**.

Once your units are on the field and tracked, you’re ready for live fire:

➡️ Continue to **[[Combat Systems and GATOR]]** to see how MSS:84 helps resolve attacks, damage, and heat without slowing the game down.
