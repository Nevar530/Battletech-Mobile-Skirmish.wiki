# Unit Management
*ComStar Tactical Division Notice: Proper unit handling reduces battlefield confusion by 87%.*

![Unit Tokens on Map](images/unit-tokens-overview.png)  
*Placeholder — several mechs placed on the map with team colors*

This page covers everything related to **adding**, **moving**, **tracking**, and **removing** units in MSS:84 — including TRS:80 imports, facing, armor, heat, and record sheets.

No complexity, no lecture. Just the tools you’ll actually use during a game.

---

# 1. Adding Units

## A) Add Units Manually
Open the **MECH** panel → *Add Mech*

You will see:
- **Mech Model**  
- **Pilot Name** (optional)  
- **Team Color** selector  
- **Add** button  

### Steps:
1. Type a mech name or code  
   - Example: *Griffin*, *GRF-1N*, *Atlas*, *AS7-D*  
2. Choose a team (Alpha, Bravo, Merc, Clan, etc.)  
3. Press **Add**  

The mech appears on the map. Drag it anywhere you like.

**Tip:** Mech database supports most standard units — if the name exists in TRS:80, MSS:84 will recognize it too.

---

## B) Import a Full Lance (TRS:80)
TRS:80 → **Export Lance** → Save `.json`

In MSS:84:
1. Open **MECH** panel  
2. Press **Import Lance**  
3. Select the `.json`  

MSS:84 instantly loads:
- All mechs  
- Pilot names  
- Gunnery/Piloting skills  
- Armor + structure values  
- Heat sinks  
- Ammo  
- Weapons  

Units spawn in the center. Drag to deploy.

This is the fastest way to set up a battle.

---

# 2. Selecting & Moving Units

### **Select a Mech**
- Click/tap its token  
- Selected units show a glow ring and rotation arrows  

### **Move a Mech**
- Click-and-drag to any hex  
- No limits enforced — players follow the tabletop rules themselves  

### **Rotate / Change Facing**
- **Q/E keys**  
- Or tap the on-screen rotation arrows  
- Facing updates immediately on the token  

Facing matters for:
- Firing arcs  
- Rear armor  
- GATOR to-hit modifiers  

---

# 3. Team Colors & Sides
![Team Colors](images/team-colors.png)  
*Placeholder — units with red/blue/green team halos*

Each unit has a **Team** assignment:
- Alpha  
- Bravo  
- Merc  
- Clan  
- Custom colors depending on build  

Team assignment affects:
- Token color  
- Roster sorting  
- Visual clarity during battles  
- Initiative grouping (soft, not enforced)  

Use teams however you like: PvP, co-op, asymmetric scenarios, etc.

---

# 4. Initiative Tracking

MSS:84 includes a simple initiative helper.

### **Roll Initiative**
In the MECH panel:
- Press **Roll Initiative** or **Roll 2d6** manually  
- Assign initiative manually or just use rolls as reference  

### **Round Flow**
Some players:
- Roll initiative  
- Mark who won  
- Move units in standard BattleTech order  
- Hit **Next Round** to clear or track phases  

MSS:84 does *not* enforce turn logic — it gives you structure without forcing you into it.

---

# 5. Opening Digital Record Sheets

![Record Sheet](images/record-sheet.png)  
*Placeholder — example sheet with some armor marked*

Every unit has a built-in, interactive **Record Sheet**.

### How to open:
- Double-click a mech  
- OR select the mech → click **Open Sheet**  
- OR open it from the Mech Roster  

### Sheets include:
- Full armor diagram  
- Internal structure  
- Heat scale  
- Ammo tracking  
- Critical slots  
- Pilot hits  
- Movement values  
- Notes

Everything saves automatically.

### Updating the sheet:
- Click armor boxes to mark damage  
- Click internals when armor is gone  
- Update heat and ammo manually  
- Mark crits / pilot injuries  
- Edit pilot skills (Gunnery/Piloting) if needed  

Sheets sync during online play when a player transmits (Uplink).

---

# 6. Damage Tracking

### **Armor**
Click armor boxes → they empty  
Once armor is zero, begin clicking **Internal** boxes

### **Structure**
Internals track center torso destruction, limb loss, engine hits, etc.

### **Critical Hits**
- Mark crits manually in the crit slots  
- Apply GATOR’s crit results to choose the affected system  
- Notes field can be used for extra detail  

### **Pilot Damage**
- Click pilot injury boxes  
- Update Gunnery penalties if applicable  

---

# 7. Heat Management
MSS:84 leaves heat management in your control.

On the sheet:
- Increase heat after firing  
- Reduce by heat sinks at end of turn  
- Apply shutdown or ammo explosion rolls manually  
- Use **Roll 2d6** or **GATOR** for heat checks  

Heat is always saved with the unit.

---

# 8. Removing Units
If a unit is destroyed or withdrawn:

### **Delete**
- Select unit → press **Delete key**  
- Or remove from roster with a **trash icon**  

### **Reinforcements**
You can add new units mid-game any time.

### **Respawn / Replacement**
Just add the unit again or re-import from TRS:80.

---

# 9. Quick Tips for Smooth Play
- **Drag first, rotate second.** Prevents accidental over-rotation.  
- **Use team colors** to keep sides immediately visible.  
- **Double-click record sheets** often — don’t forget armor!  
- **Use GATOR** when rolls get complicated.  
- **Export your scenario** if you’re about to take a break.  

---

# Where to Next?
**→ [Combat Systems & GATOR](Combat-Systems-and-GATOR)**  
To-hit resolution, modifiers, heat, hit locations, and cluster rolls.

**→ [Networking & Uplink](Networking-and-Uplink)**  
Remote play, syncing etiquette, and multiplayer rooms.

---

# Image Checklist (Page 4)
Create the following screenshots:

- `images/unit-tokens-overview.png` — units on map, team colors visible  
- `images/team-colors.png` — clear shot of multiple team colors  
- `images/record-sheet.png` — mech sheet open with armor + heat visible  

---

*ComStar Advisory: unit mismanagement reduces operational lifespan. Handle with care.*
