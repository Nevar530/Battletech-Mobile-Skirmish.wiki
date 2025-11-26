# Combat Systems and GATOR
*Certified by ComStar Division of Applied Ballistics & Simulated Engagements.*

![Combat Overview](images/combat-overview.png)  
*Placeholder — two mechs facing each other with GATOR open*

Combat in MSS:84 is fast, clean, and visual.  
The app never gets in your way — it simply tracks what you tell it and helps automate rolls when you want it to.

This page covers:
- Movement considerations  
- Basic to-hit logic  
- GATOR Combat Console  
- Attack roll examples  
- Cluster hits & crits  
- Heat tracking  
- Quick dice tools  

Let’s get started.

---

# 1. Movement & Facing (Combat-Relevant Basics)
Although MSS:84 doesn’t enforce rules, it supports tabletop combat logic visually.

### **Facing**
- Rotate with **Q/E** or on-screen arrows  
- Facing determines arcs for:
  - Front-shot locations  
  - Rear-shot locations  
  - GATOR shot tables (Front/Rear toggle)

### **Movement**
Players enforce movement rules, but MSS:84 helps you *visualize* movement:
- Drag unit → new hex  
- Use **right-click + drag** to measure hex distance  
- Track movement for:
  - Target Movement Modifier (TMM)  
  - Line of fire considerations  
  - Attack difficulty  

Movement matters for GATOR calculations — more on that below.

---

# 2. Line of Sight (Player Managed)
LOS is handled by players, just like the physical tabletop.

MSS:84 assists by:
- Showing elevation differences  
- Highlighting terrain & cover  
- Displaying structure heights  

If you need exact LOS logic:
- Use elevation  
- Use structures as blockers  
- Use GATOR’s terrain toggles (Light Woods, Heavy Woods, Partial Cover)

---

# 3. Opening the GATOR Console
![GATOR UI](images/gator-ui.png)  
*Placeholder — full GATOR console open*

Open **MECH** Panel → **Open GATOR**

GATOR is the heart of digital combat:
- Calculates your target number  
- Rolls 2d6  
- Determines hit or miss  
- Rolls hit location  
- Rolls cluster hits (missiles, LB-X)  
- Rolls for critical hits  
- Provides a readable summary

You still apply damage manually — GATOR simply speeds up the calculations.

---

# 4. The GATOR Formula (Simple)
GATOR walks you through the same modifier stack BattleTech uses.

### **G** — *Gunnery Skill*  
Pilot’s base to-hit value.

### **A** — *Attacker Movement*  
Stationary / Walk / Run / Jump.

### **T** — *Target Movement Modifier*  
How far the target moved.

### **O** — *Obstacles & Terrain*  
Light woods, heavy woods, partial cover, smoke, darkness, etc.

### **R** — *Range*  
Short / Medium / Long.

You enter these via simple buttons and dropdowns.

---

# 5. Making an Attack (Step-by-Step)

### Example:
Your **Hunchback** fires AC/20 at a **Griffin**.

1. Select the attacker in MSS:84  
2. Open **GATOR**  
3. Fill in:
   - Gunnery: **4**  
   - Attacker Movement: **Walked**  
   - Target Movement: **3 hexes = +1**  
   - Terrain: **Light Woods (+1)**  
   - Range: **Short**  
4. GATOR displays **Target Number: 7+**  
5. Press **ROLL**  
6. GATOR outputs:
   - **HIT!**  
   - *Location: Right Torso*  
   - *Damage: 20*  
   - *Crit Chance: 1 check*  

### Apply Damage:
- Open the Griffin’s record sheet  
- Mark 20 armor damage on RT  
- If internals remain, apply crit check  

Fast. Clear. No rulebook flipping.

---

# 6. Cluster Weapons

GATOR handles missile and shotgun-style rolls.

### For LRMs:
- GATOR rolls 2d6 cluster table  
- Displays how many missiles hit  
  - Example: *“6 Missiles Impact”*  
- You apply that many damage points in 5-point groups

### For LB-X Cluster:
- Rolls each cluster individually  
- Outputs pellet count and hit location  

### For Ultra ACs:
- Asks if firing in *Double* mode  
- Rolls twice automatically if enabled

---

# 7. Critical Hits
GATOR detects when internal damage occurs:
- If internals are hit, GATOR rolls crit chance  
- Displays the number of criticals (0–3)  
- You choose which slot is hit based on hit location table

Record crits on the mech’s sheet.

---

# 8. Heat Tracking
![Heat Meter](images/heat-meter.png)  
*Placeholder — heat bar or sheet heat track*

MSS:84 includes a full **heat scale** inside each mech’s sheet.

### Increase Heat:
- Add heat from firing weapons  
- Add heat from jump movement  
- Add heat from standing in fire or underwater rules (player managed)

### Decrease Heat:
- Subtract total heat sinks at end of turn  

### Overheat Checks:
Use:
- **Roll 2d6** (quick roller)  
- Or GATOR (for PSRs or shutdown checks manually)

The heat meter stays synced with the unit state.

---

# 9. Dice Roller (Quick Rolls)

For anything *not* tied to combat:
- Initiative  
- PSRs  
- Ammo explosion checks  
- Crit location within a hit table  
- Morale checks (if using optional rules)

Open **MECH** panel → **Roll 2d6**

Fast, reliable, no physical dice required (unless you prefer them).

---

# 10. Combat Tips for MSS:84

- **Use GATOR** for anything with multiple modifiers  
- **Double-click sheets** frequently to avoid missed damage  
- **Use right-click measure** to track legal movement distances  
- **Rotate first, move second** when lining up firing arcs  
- **Apply heat at the end of each turn** so sheets stay accurate  
- **Transmit** during online play after resolving all attacks  

MSS:84 excels at reducing busywork — use it to focus on actual tactics.

---

# Where to Next?
**→ [Networking & Uplink](Networking-and-Uplink)**  
Learn remote play, syncing etiquette, and room codes.

**← [Unit Management](Unit-Management)**  
If you need a refresher on sheets, movement, or adding units.

---

# Image Checklist (Page 5)
Capture and save:

- `images/combat-overview.png` — two mechs firing / combat scene  
- `images/gator-ui.png` — full GATOR console open  
- `images/heat-meter.png` — heat meter or sheet heat section  

---

*ComStar reminds operatives: GATOR accuracy exceeds battlefield dice superstition by 99.4%.*  
