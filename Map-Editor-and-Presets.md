# Map Editor and Presets

![Map Editor Overview](images/wiki/map-editor-overview.png)  
*The Map panel open with Terrain, Height, Cover, and Structures tools.*

Designing a battlefield is a core part of BattleTech, and MSS:84 gives you a complete in-app editor to build hex maps quickly and visually.  
All map-editing tools live inside the **MAP** panel (left sidebar). Use them to paint terrain, sculpt elevation, add cover, place structures, and load preset battlefields.

This page covers every tool available.

---

# 1. Terrain, Height & Cover Painting

![Quick Paint Tools](images/wiki/map-quick-tools.png)  
*Quick Paint section: terrain type, elevation, and cover level.*

Every hex in MSS:84 has **three editable properties**:
- **Terrain** (grass, water, asphalt, etc.)
- **Elevation** (height level 0+)
- **Cover** (None, Light, Medium, Heavy)

You can paint these individually or together.

---

## A. Terrain Layer
Terrain changes the hex’s surface (grass, dirt, water, urban, etc.).

**To paint terrain:**
1. Open **MAP → Terrain**  
2. Select a terrain type  
3. Click hexes or click-drag to paint an area  

**Fill Map:**  
Use the **Fill Terrain** button to cover the entire map with a single terrain type without altering elevation or cover.

---

## B. Elevation Layer

![Elevation Markers](images/wiki/map-elevation.png)  
*Elevation numbers appear directly on hexes.*

Elevation determines hills, rises, cliffs, and valleys.

**To adjust height:**
- Select **MAP → Height**
- **Left-click** = raise height  
- **Right-click** = lower height (or Ctrl+Left depending on platform)

Hexes show their height as small numeric overlay markers.

### Elevation affects Line of Sight  
Higher hexes can block visibility behind them. MSS:84 automatically calculates elevation differences when using the LoS tool.

---

## C. Cover Layer

![Cover Examples](images/wiki/map-cover-levels.png)  
*Light, Medium, and Heavy cover displayed on hexes.*

Cover marks forests or vegetation:
- **Light**
- **Medium**
- **Heavy**

Cover icons appear directly on the map (L/M/H indicators).

Cover is a **visual reminder** for tabletop play.  
When using GATOR, simply add the modifier based on the cover type.

---

# 2. Quick Paint Mode

![Quick Paint Panel](images/wiki/map-quick-paint.png)

Quick Paint allows you to set **Terrain + Height + Cover** all at once.

1. Open **Quick Paint**
2. Choose:
   - Terrain type  
   - Height level  
   - Cover level  
3. Click **Paint**
4. Click or drag across the map

### Eyedropper Tool
- **Alt + Click** a hex to sample its terrain, height, and cover  
- Quick Paint automatically loads those values

### Clear Tool
Resets a hex to default (flat, open terrain).

---

# 3. Structures Layer

![Structure Placement](images/wiki/map-structure-place.png)  
*Selecting a building and placing it onto a hex.*

MSS:84 includes a catalogue of placeable battlefield structures:
- Buildings  
- Walls  
- Gates  
- Bridges  
- Urban props  
- Scenario objective pieces  

These are defined in the app’s internal Structure Catalog.

---

## Placing Structures

1. Open **MAP → Structures**
2. Select a **Type**  
3. Select a **Structure** within that category  
4. Click **Place**  
5. Click a hex on the map to drop the structure

Structures snap to the hex center.

---

## Moving / Rotating / Deleting

**To move:** click and drag the structure  

**To rotate:**  
- Click to select → use **↺ / ↻** buttons  
- Or **Q / E** keys while a structure is selected

**To delete:**  
- Select the structure  
- Press the **🗑 delete** button  
- Or click Delete then click the structure

---

## Structure Height & LoS
Many structures have a defined **height** (e.g., 2-story or 3-story).  
This height is included in Line of Sight, letting buildings block fire realistically.

Structures are included when:
- Autosaving  
- Exporting scenario JSON  
- Loading presets

---

# 4. Preset Battlefields

![Preset List](images/wiki/map-presets.png)  
*Preset map dropdown with Neoprene, River Valley, City Block, etc.*

If you want a ready-to-play map:

1. Open **MAP → Preset Maps**
2. Choose:
   - Map size (Neoprene 31×17, Double 62×17, Four-Board 30×34)  
   - Prebuilt terrain themes (City Block, River Valley, Crater Field, Badlands, Ridge & Stream, etc.)
3. The selected map instantly loads into the editor.

### Important
Loading a preset **replaces your current map**.  
Export first if you want to keep your previous work.

---

# 5. Grid Settings (Advanced)

![Grid Settings](images/wiki/map-grid-settings.png)  
*Grid size and hex options.*

You can change the shape and size of the battlefield:

- Columns (width)  
- Rows (height)  
- Hex size (default ~120px)

After adjusting values:
- Click **Regenerate Grid** to build a new blank battlefield

Resetting the grid clears your map, so save first if needed.

---

# 6. Overlays & Labels

![Map Labels](images/wiki/map-overlays.png)

The editor shows:
- Terrain abbreviations  
- Height numbers  
- Cover indicators  

Use these while editing or leave them visible during play.

These overlays update automatically as you change hex properties.

---

# 7. Undo / Redo

![Undo Redo](images/wiki/map-undo-redo.png)

During editing:
- **Undo** reverses your last action (terrain paint, structures, height, etc.)
- **Redo** reapplies an undone action

Useful when sculpting large areas or correcting accidental paint strokes.

---

# 8. Creating a Battle Map – Workflow Example

1. **Fill Terrain** → Grass  
2. **Height Tool** → sculpt hills (e.g., Height 1–3)  
3. **Cover Tool** → place Light/Heavy woods on slopes  
4. **Structures** → add buildings or walls for objectives  
5. **Presets** (optional) → load a theme and tweak it  
6. **Export** if you want to reuse the map later

Once the battlefield looks right, move on to deploying your units:

➡️ **[[Unit Management]]**

