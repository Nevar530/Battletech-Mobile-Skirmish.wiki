# Map Editor and Presets
*A ComStar-certified terrain fabrication interface for battlefield deployment.*

![Map Editor Panel](images/map-editor-panel.png)  
*Placeholder — left panel open showing terrain tools*

The Map Editor is the heart of MSS:84.  
If you’ve ever drawn a BattleTech map by hand, this is that — but faster, cleaner, and impossible to smudge.

This page explains how to build, shape, save, and reuse your battlefields.

---

# 1. Opening the Map Tools Panel
Tap the **MAP** button in the top bar (usually left side).  
This opens the **Terrain Fabrication Panel**, where all editing tools live.

The panel contains:
- **Quick Tools** (Height, Terrain, Cover, Clear)  
- **Terrain Types Menu**  
- **Elevation Controls**  
- **Cover Controls**  
- **Structure Placement**  
- **Preset Maps**  
- **Map Export / Import**

You can collapse the panel at any time to regain screen space.

---

# 2. Understanding Terrain Layers
Every hex has **three independent layers**:

### **1) TERRAIN TYPE**  
Grass, water, sand, asphalt, city tiles, concrete, ice, etc.

### **2) ELEVATION (HEIGHT)**  
Ground level, hills, plateaus, ridges.

### **3) COVER**  
Light woods, heavy woods, or no cover.

These layers stack.  
Example: *Grass terrain + elevation 2 + heavy woods = wooded hill hex.*

---

# 3. Painting Terrain
![Terrain Painting](images/terrain-painting.png)  
*Placeholder — painting water or grass*

### **Choose Tool:**  
In the Map panel, select **Terrain**.

### **Choose Type:**  
Pick a terrain from the dropdown:
- Grass  
- Water  
- Sand  
- Asphalt  
- Urban  
- Rubble  
- Ice  
*(List depends on your MSS:84 version)*

### **Paint:**  
Click or drag across hexes to apply terrain.

**Undo/Redo** works at all times — make mistakes freely.

---

# 4. Setting Elevation
![Elevation Tool](images/elevation-tool.png)  
*Placeholder — height tool active*

Select **Height** from the Quick Tools.

You can:
- **Left-click:** raise a hex  
- **Right-click:** lower a hex  
- **Use dropdown:** apply an exact height level  

Elevation affects:
- Line of sight  
- Movement interpretation  
- GATOR attack modifiers (if you tell it the terrain)

Use elevation to create:
- Ridges  
- Plateaus  
- Craters  
- Step hills  
- Canyon walls

---

# 5. Adding Cover (Woods)
![Cover Tool](images/cover-tool.png)  
*Placeholder — hexes with cover indicators*

Select **Cover**.

Click to cycle:
- No cover → Light woods → Heavy woods → (back to none)

Woods affect:
- Defense modifiers  
- Movement interpretation  
- GATOR calculations (when selected)

Use woods to make:
- Forest lines  
- Ambush zones  
- Defensive pockets  
- Soft map edges

---

# 6. Structures & Objectives
![Structure Placement](images/structure-placement.png)  
*Placeholder — placing a building on a map*

The **Structures** section allows you to drop 2D Top Down style tactical props:
- Buildings  
- Walls  
- Turrets  
- Bunkers  
- Ruins  
- Bridges  
- Custom shapes from your catalog  

### **How to place:**
1. Open **Structures**  
2. Choose a category  
3. Choose an object  
4. Click **Place**  
5. Click hexes to drop structures

### **Move or rotate:**
- Select the structure  
- Drag to reposition  
- Rotate with **Q/E** or rotation buttons  
- Delete with **🗑** icon

Structures have **height values**, so they block line of sight just like hills.

---

# 7. Using Preset Maps
![Preset Maps](images/preset-maps.png)  
*Placeholder — preset dropdown open*

MSS:84 comes with ready-made templates and themed battlefields.

Open **Preset Maps** to load:
- **Neoprene 31×17** layouts  
- **Paper 17×22** layouts  
- **City Grid maps**  
- **Lunar Basin**  
- **River Valley**  
- **Crater Field**  
- **Snowfield**  
*(Exact list depends on your build)*

### Loading a preset:
- Click the preset name  
- The entire map resets to that design

**Note:** loading a preset replaces your current map — export your map first if you want to keep it.

---

# 8. Saving & Loading Maps

### **Auto Save**
MSS:84 automatically saves your current battlefield to your browser.  
Just close the tab — when you reopen, your map returns exactly as you left it.

### **Export Map / Scenario (JSON)**
Top toolbar → **Export**  
This creates a `.json` file containing:
- Terrain  
- Height  
- Cover  
- Structures  
- Units (optional, if placed)

Great for:
- Sharing custom maps  
- Backing up designs  
- Sending scenarios to friends

### **Import Map / Scenario**
Top toolbar → **Import**  
Load any previously saved `.json` to instantly rebuild the battlefield.

---

# 9. Fast Map-Building Tips

### **Want a map in 10 seconds?**
1. Open **Presets**  
2. Choose **Neoprene: Grasslands**  
3. Add Light Woods along edges  
4. Add a ridge (height 1–2)  
5. Save or start deploying units

### **Want a city?**
- Load **City Block** preset  
- Add buildings + roads  
- Add rubble or fire areas for atmosphere

### **Want randomness?**
- Paint elevation in loose sweeps  
- Scatter woods  
- Use structures to create asymmetric objectives

---

# Where to Next?
**→ [Unit Management](Unit-Management)**  
Deploy units, assign pilots, track armor, and use the integrated sheets.

**→ [Combat Systems & GATOR](Combat-Systems-and-GATOR)**  
Resolve shots, track heat, and roll attacks with the GATOR console.

---

# Image Checklist (Page 3)
Save these when you take screenshots:

- `images/map-editor-panel.png` — Left map tools panel open  
- `images/terrain-painting.png` — Painting terrain onto hexes  
- `images/elevation-tool.png` — Height tool active on hills  
- `images/cover-tool.png` — Woods/cover on hexes  
- `images/structure-placement.png` — Building being placed  
- `images/preset-maps.png` — Preset map dropdown open  

---

*ComStar reminds operatives: a well-prepared battlefield is half the victory.*
