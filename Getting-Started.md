Getting Started

Launching the App: To start using MSS:84, simply open the app’s URL in your web browser (on a tablet or computer for best results). Upon launch, you’ll see a brief retro “boot sequence” and then the main interface will appear. There is nothing to install – the app runs in the browser, and after first load it can run offline. Use Chrome, Firefox, or Edge for best compatibility (mobile browsers on tablets work; phone screens are not recommended due to size)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L99-L101)
.

Interface Overview: The MSS:84 interface consists of a central hex map and a few control panels:

Top Bar: Contains global controls – Undo/Redo arrows, Zoom In/Out buttons, a Re-center button (to reset the map view), and the “Uplink”/“Transmit” buttons for online play. There is also a toggle to open the left panel (“Map”) and right panel (“Mech”), and an indicator for online sync status.

Left Panel (Terrain Tools): This panel (titled Terrain Tools) is where you create or load the battlefield. Here you can paint terrain, adjust heights, add cover, place structures, and load map presets. (See Map Making below for details.)

Right Panel (Mechs & Utilities): This panel is for managing units and other utilities. Here you can add BattleMechs, import lances, manage initiative, roll dice, open the GATOR console, and access Flechs Sheets integration. (See Mech Management below for details.)

Hex Map Stage: The large central area is the hex grid map where units and terrain appear. You can pan the view by dragging (or with arrow keys) and zoom with the mouse wheel or touch pinch. Hex coordinates and other overlays will appear here as you build the map and play.

When you first load the app, the map starts as a blank hex grid. To begin a game, follow these general steps:

Set Up the Map: Open the left Terrain Tools panel (click the “Map” button in the top bar). From here you can paint terrain and elevation, or simply load a predefined preset map to save time. For a quick start, select a preset battlefield from the dropdown (for example, a “Grasslands” or “City Block” layout) which will auto-fill the map with terrain and dimensions. You can also adjust the grid size (number of hex columns/rows) if needed. See Map Making for full details on customizing the map.

Deploy Units: Next, add some mechs to the map. Open the right Mechs & Utilities panel (click “Mech” in the top bar). In the Add Mech section, you can either type a known mech model (e.g. "GRF-1N" or "Griffin 1N") and click Add Mech, or use the Import button to load a lance JSON file (exported from the TRS:80 app) to add multiple units at once. Each added mech will appear as a token on the hex map (by default at the center of the map) with an associated colored base and label. You can assign a pilot name and a team (Alpha/Bravo/Clan/Merc) before adding, to organize sides. See Mech Management for details on unit adding and importing.

Start Playing: With the terrain set and units deployed, you are ready to play. Use the mouse to select and move your mech tokens on the map (drag-and-drop to reposition them hex by hex). Rotate a unit to change its facing by either pressing the Q/E keys (Q = rotate 60° left, E = 60° right) or by clicking the small rotate buttons that appear near a selected token
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L52-L55)
. You can toggle on helpful overlays: for example, press L or click the LOS icon to display line-of-sight beams, and toggle the ruler icon to enter measuring mode for ranges. When a mech fires or takes damage, open its record sheet (by double-clicking the mech token) to mark off armor boxes, heat, ammo, etc. These tools are explained more in Combat & Sheets.

Saving & Resuming: There’s no need to manually save; the app auto-saves your entire game state (map and mechs) in your browser’s storage whenever you make a change
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L70-L76)
. If you refresh or close and reopen later on the same device, it will reload exactly as you left it with all units and terrain intact. However, you can also explicitly save or load states using the Export and Import buttons (JSON format) in the Mech Roster section – useful for backing up a scenario or transferring it to a different device. To take a snapshot of the map, use the Capture function (camera icon) if available, or simply take a screenshot; the app can also output a PNG of the board.

Once you’re comfortable with the basics, you can explore more advanced features like remote play (Online Play section) and optional tools. The learning curve is gentle – many controls are intuitive (drag to move, click buttons to toggle panels), and a handy Cheat Sheet is provided for quick reference of controls and hotkeys.