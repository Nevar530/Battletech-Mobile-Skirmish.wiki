Map Making

Designing the battlefield is a big part of BattleTech, and MSS:84 provides robust tools to create or modify your hex map. All map editing controls live in the Terrain Tools panel (open the left panel by clicking the “Map” button on the top bar). Here’s how to use the map-making features:

Terrain and Elevation Painting: You can “paint” each hex with a terrain type, an elevation height, and a cover level. Click on Terrain, Height, or Cover modes (the Quick Tools buttons) to toggle the editing mode, or use the combined Quick Paint section for setting specific values. For example, to raise or lower ground height: select the Height tool, then click on hexes to increase their level. To lower a hex’s elevation, you can right-click it (or use Ctrl+click depending on your platform) – the hint text indicates hotkeys: Left-click = Height, Right-click = Terrain, Ctrl+Left = Cover, Ctrl+Right = Clear in the quick mode
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L204-L212)
. Terrain types include Grass, Water, Asphalt, etc., and cover can be None, Light, Medium, or Heavy (which represent things like light/heavy woods)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L59-L67)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L115-L119)
.

Terrain Layer: Changes the ground surface of a hex (e.g., grass vs. water). Different terrain may just be cosmetic in the app (no movement cost enforcement) but serves as a visual cue. Choose a terrain from the dropdown and use Paint mode to apply it to hexes. You can also use Fill Terrain to fill the entire map with one terrain in one click, without altering heights or cover
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L280-L289)
.

Elevation Layer: Each hex has a height level (ground level 0 by default). Use the Height tool to raise or lower hexes. Hill and valley hexes will display their height number as an overlay on the hex. Elevation affects line-of-sight calculations automatically – higher hexes can block LOS, and the app simulates “shadow” areas behind tall elevation changes.

Cover Layer: You can mark a hex as having Light, Medium, or Heavy cover (or none) to indicate forest or similar terrain that grants cover. Cover is shown by a small icon or ring on the hex (for example, a ring for woods). This is mainly a visual reminder; however, the GATOR attack calculator does allow you to include cover modifiers. Typically, Light cover = +1 defensive modifier, Heavy = +2, which you’d account for when using GATOR or resolving attacks.

When using Quick Paint, you can set specific terrain, height, and cover values all at once, then click and drag on the map to paint those attributes onto multiple hexes quickly. For example, set Terrain = Water, Height = 0, Cover = None, click Paint, and drag across an area of the map to create a lake. If you want to sample what’s already on a hex, use Alt+Click on that hex to eyedropper its current settings
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L209-L216)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L230-L236)
, then you can paint with those. The Clear tool will reset a hex to default (clearing any terrain/cover overrides back to baseline flat open terrain).

Structures Layer: MSS:84 features a Structures module for placing fixed objects like buildings, walls, bridges, or other battlefield structures. In the Terrain Tools panel, scroll to the Structures section. Here you have a catalog of structure types and pieces (the lists are populated from an internal catalog). Select a Type (category of structure) and then a specific Structure from the second dropdown – for example, choose type “Building” and then a particular size of building. Click the Place button (it will highlight as active), then click on the map hex where you want to put that structure. The object will appear on the hex, snapped to the hex center. You can then drag it to reposition (if allowed) or rotate it. Use the rotate left/right buttons (↺ and ↻) or press Q/E while the structure is selected to rotate it in 60° increments
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L242-L250)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L275-L278)
. If you need to delete a structure, select it (click on it so it’s highlighted) and click the 🗑 delete button in the panel – or click the delete button and then click the structure on the map.

Structures have a height property as well; for example, a building might count as 2 or 3 levels tall. This height is taken into account for line of sight blocking (a tall building will act like elevated terrain for LOS). Structures are saved as part of the map state (and included if you export a map preset JSON). They add a visual element of urban or objective-based combat to your maps. To stop placing structures, click the Select/Move tool for structures to exit placement mode.

Preset Battlefields: If you don’t want to hand-craft a map, MSS:84 provides a number of ready-made battlefield layouts. In the Terrain Tools panel, find Preset Maps. The dropdown includes different map sizes (e.g., “Neoprene (31×17)” which is a standard full map sheet, or multi-maps like “Double Neoprene (62×17)” and “Four Paper (30×34)” for combining boards) as well as sample terrain setups: grasslands, river valley, crater field, ridge & stream, city block, etc. Selecting a preset from the list will instantly generate that map. For example, choosing Neoprene: City Block (31×17) will paint a city layout with streets and buildings on a 31x17 hex grid. Presets are a fast way to get playing, and you can modify them further after loading (the structures and terrain from presets can be edited).

Keep in mind that loading a preset will overwrite your current map design. If you want to start from scratch, you can always use the Clear Map button to wipe to a blank plain, or adjust the Grid Settings first (set your desired number of columns, rows, and hex size, then click Regenerate Grid to create a new empty grid)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L320-L328)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L329-L337)
. The default hex size (120px) corresponds roughly to 1.25″ hexes for scale – you can make them larger or smaller on screen as needed.

Map Overlays and Labels: As you edit terrain, you might notice small text labels or markers on the hexes. The app can overlay indicators for terrain type, height level, and cover. For example, a hex of elevation 2 might show a tiny “2” on it, and a Heavy woods hex might show an “H3” (the app’s shorthand for heavy cover)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L26-L34)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L115-L119)
. These overlays update automatically as you edit and are there to help you see at a glance what each hex’s properties are. You can leave them on during play or ignore them if you find the map visually clear enough without labels.

Undo/Redo: During map creation, if you make a mistake (paint the wrong hex, etc.), you can undo your last action using the Undo button in the top bar (or Ctrl+Z). Likewise, you can redo an undone action (Ctrl+Y). The app supports a history of edits, making it easy to revert changes if needed. Terrain painting, structure placement, and unit placement all count as actions that can be undone.

Design your map to fit your scenario – whether it’s an open field, dense city, or rugged badlands, MSS:84 gives you the tools to recreate it. Once the battlefield is ready, you can focus on deploying and commanding your units.

Images: Map editing interface example – terrain paint tools and elevation indicators (see images/wiki/paint_tools.png and images/wiki/height_levels.png). Cover and Structures – e.g. a heavy woods hex with cover ring, and a placed building (images/wiki/cover_ring.png, images/wiki/structures.png). These show how the map overlays appear when editing.