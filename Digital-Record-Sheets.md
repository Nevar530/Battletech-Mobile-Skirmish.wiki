# Digital Record Sheets
*ComStar Technical Archive 84-RS: Authorized for MechWarrior field reference.*

![Record Sheet Overview](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/sheets/open-sheet.png)  
*Placeholder — full sheet screenshot with armor + heat visible*

MSS:84 includes **fully interactive BattleTech-style record sheets** for every unit on the map.  
These sheets replace paper, save automatically, and sync during online play.

They are simple, fast, and accurate — everything a BattleTech player actually needs.

This page covers:
- Opening sheets  
- Armor & structure  
- Heat  
- Ammo tracking  
- Critical hits  
- Pilot injuries  
- TRS:80 integration  
- Multiplayer sheet syncing  

---

# 1. Opening a Record Sheet
There are three ways:

### **A) Double-click** a unit on the map  
Fastest method.

### **B) Select the unit → press “Open Sheet”**  
Appears in the MECH panel.

### **C) Open from the Mech Roster**  
Useful when the map is crowded.

Multiple sheets can be open at once — useful during combat-heavy rounds.

---

# 2. Armor Tracking

![Armor Section](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/sheets/armor-tab.png)  
*Placeholder — armor boxes partially marked*

The armor grid matches the classic BattleTech layout:
- Head  
- Center Torso  
- Left/Right Torso  
- Arms  
- Legs  
- Rear armor where applicable

### **Click armor boxes** to mark damage.  
They turn empty, showing instant visual confirmation.

Armor updates:
- Save automatically  
- Sync to Uplink opponent when you Transmit  

When a section’s armor reaches zero, move on to structure.

---

# 3. Internal Structure

![Structure Section](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/sheets/internals.png)  
*Placeholder — internal structure boxes visible*

Internal tracking follows the same logic:
- Click internal boxes as they take damage  
- CT destruction or limb loss is obvious at a glance  
- Use the notes field for special cases (engine hits, gyro damage, etc.)

**Critical hits appear during internal damage**, handled on the crit diagram.

---

# 4. Heat Management

![Heat Track](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/sheets/heat.png)  
*Placeholder — heat track at ~8–10 heat*

The heat track sits prominently on the sheet.

### Increase:
- Add heat from firing  
- Add jump heat  
- Add environmental heat (if used)

### Decrease:
- Subtract heat sinks at end of turn

MSS:84 does not auto-calc heat — it gives you **full manual control**, just like tabletop.

**Overheat checks:**  
Use the built-in 2d6 roller or GATOR for shutdown rolls / ammo explosion checks.

---

# 5. Weapon & Ammo Tracking

![Ammo Section](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/sheets/weapons-ammo.png)  
*Placeholder — ammo line showing remaining shots*

Ammo-based weapons include:
- LRM racks  
- SRM racks  
- Machine guns  
- Autocannons  
- Gauss rifles  
- LB-X ACs  
- Ultra ACs  
…and anything else from TRS:80’s export.

### Adjusting Ammo:
Click minus/plus icons (or click the number field depending on version) to:
- Track every shot  
- Track empty bins  
- Track AC ammo explosion risk

Ammo state:
- Saves automatically  
- Syncs during Transmit in online games  

---

# 6. Critical Hit Diagram

![Crit Section](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/sheets/crits.png)  
*Placeholder — crit table with 1–2 crits marked*

The crit table matches standard locations:
- Head  
- CT  
- L/R Torso  
- Arms  
- Legs  

### Mark crits:
- Click boxes to fill  
- Use notes for weapon jams, dead actuators, etc.  
- Apply GATOR’s crit result to the proper slot manually

This keeps sheets fast and flexible.

---

# 7. Pilot Data & Injuries

![Pilot Section](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/sheets/pilot-section.png)  
*Placeholder — pilot stats with one injury marked*

Pilot block includes:
- Pilot name  
- Gunnery  
- Piloting  
- Injury track  

### Updating Skills:
Click Gunnery / Piloting numbers to adjust (useful for house rules).

### Injuries:
Click injury boxes to mark pilot hits.  
This persists and syncs with Uplink.

---

# 8. TRS:80 Integration (Auto-Filled Sheets)
When importing from TRS:80:
- Armor values  
- Internal structure  
- Heat sinks  
- Weapon lists  
- Ammo loads  
- Pilot name  
- Gunnery/Piloting  
- Movement values  

All transfer directly into MSS:84 record sheets.  
Nothing needs to be typed by hand.

This makes **TRS:80 → MSS:84** the cleanest workflow for digital games.

---

# 9. Multiplayer Sync Behavior
Record sheets are part of the transmitted battle state.

When you press **TRANSMIT**:
- All armor changes  
- All heat updates  
- All ammo changes  
- Any crits/pilot injuries  
- All sheet notes  

…are sent to the other player instantly.

If a sheet looks wrong, simply ask your opponent to **Transmit** once.  
You’ll be fully synced.

---

# 10. Quick Sheet Tips
- **Open sheets during combat** — leave them up beside GATOR.  
- **Mark damage immediately** so nothing gets forgotten.  
- **Use the notes box** for engine hits, actuator issues, or destroyed weapons.  
- **Keep pilot injuries updated** — they affect PSRs and Gunnery.  
- **Export scenarios** if you want to preserve sheet states between sessions.

---

# Where to Next?
**← [Unit Management](Unit-Management)**  
Mechanics of selecting, rotating, and adding units.

**← [Combat Systems & GATOR](Combat-Systems-and-GATOR)**  
Integrate sheets with combat resolution.

**→ [Back to Overview](MSS84-Overview)**

---

# Image Checklist (Page 7)
Create the following screenshots:

- `images/wiki/sheet-overview.png` — full sheet with armor, heat, ammo visible  
- `images/wiki/sheet-armor.png` — close-up of armor grid  
- `images/wiki/sheet-structure.png` — internal structure section  
- `images/wiki/sheet-heat.png` — heat track with moderate heat  
- `images/wiki/sheet-ammo.png` — ammo tracking area  
- `images/wiki/sheet-crit.png` — critical hit diagram  
- `images/wiki/sheet-pilot.png` — pilot info block with at least one injury marked  

---

*ComStar Notice: Digital record sheets reduce battlefield errors, paperwork, and pilot blame logs by 72%.*
