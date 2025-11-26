Cheat Sheet

When playing MSS:84, keep these quick reference tips in mind. This cheat sheet summarizes common controls, hotkeys, and steps:

General UI & Navigation:

Pan Map: Drag with middle-mouse or hold Space and drag with left mouse. Arrow keys also pan the view.

Zoom: Mouse Wheel up/down to zoom in/out. (- and + keys or = also zoom out/in on keyboard). On touch devices, pinch to zoom.

Re-center Map: Press 0 (zero) to re-center the map on the origin (useful if you’ve scrolled far)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L104-L108)
.

Fullscreen: Press F to toggle fullscreen mode for the app (immersive view)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L454-L457)
.

Undo/Redo: Press Ctrl+Z to undo the last terrain/unit placement action, Ctrl+Y to redo. You can also click the Undo/Redo arrow icons on the top bar.

Open/Close Panels: Click the Map button (🛰️ Map) on the top bar to toggle the left Terrain Tools panel. Click Mech (🛠️ Mech) to toggle the right Mechs & Utilities panel
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L154-L162)
. You can hide panels to see more map, and reopen as needed.

Map Editing Tools (Left Panel):

Terrain Painting: Select Terrain, Height, or Cover mode under Quick Tools. Then:

Left-click on a hex to apply that mode (e.g., raise height by +1 each click in Height mode, cycle terrain type in Terrain mode, increase cover in Cover mode).

Right-click applies the secondary function (e.g., lower height by –1, or maybe cycle backwards).

Ctrl + Left-click = Cover mode quick toggle (if not already in cover mode).

Ctrl + Right-click = Clear a hex to default.

Quick Paint (Fixed Values): In Quick Paint section, choose specific Terrain type, Height level, Cover level from the dropdowns, then click Paint. Now click or drag across hexes on the map to apply those exact values
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L230-L236)
. Use Alt+Click on a hex to sample its current terrain/height/cover settings (eyedropper)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L230-L236)
.

Clear Terrain: In Quick Paint, the Clear button will reset the selected hexes to Terrain=Grass (or default), Height=0, no cover (it sets your paint values to 0/None and enters paint mode)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L1636-L1644)
. You can also use the dedicated Clear Map button under Grid Settings to wipe the whole map clean
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L328-L336)
.

Fill Terrain: To fill the entire map with one terrain type (keeping heights and cover unchanged), use the Fill map with dropdown and click fill
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L280-L289)
. This is great for setting a base terrain.

Structures: To place structures, open the Structures section:

Select a Type and a Structure from the lists.

Click Place, then click on a hex to drop it
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L251-L260)
.

Use Q/E keys (or the rotate buttons) while a structure is selected to rotate it 60°
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L275-L278)
.

To remove a structure, select it and click the trashcan button (or click trash then the structure).

Toggle between Select/Move and Place modes as needed – only one mode is active at a time.

Grid Settings: Adjust Columns/Rows and hex size then click Regenerate Grid to create a new blank grid of that size
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L320-L328)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L329-L337)
. (Caution: This erases current terrain.) Use presets for predefined sizes and layouts.

Labels Overlay: The map automatically shows small labels for height (numbers) and cover (L1, M2, H3 for Light/Med/Heavy) on hexes. Terrain type may show as a letter if applicable. These are automatic; no user toggle needed (aside from turning off panels if you want a cleaner screenshot).

Mech & Token Controls (Right Panel and Map):

Add Mech: Enter Mech name/model, Pilot name (optional), select Team, click Add Mech. Token appears on map
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L354-L362)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L370-L379)
.

Import Mechs: Click Import in the Mech Roster section, choose a JSON file (exported lance). All those units will load onto map
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L117-L125)
.

Select Unit: Click a mech token on the map to select it. The selected token is highlighted with a ring.

Move Unit: Drag the selected mech token to a new hex.

Rotate Unit: With a unit selected, press Q (turn 60° left) or E (60° right) to change facing
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L52-L55)
. On touch, tap the on-map rotate ⟲/⟳ buttons that appear near the token.

Change Unit Size: Press + or - (keyboard) while a token is selected to scale its size slightly (if needed to differentiate or just visual preference).

Change Team Assignment: Press [ or ] (square bracket keys) to cycle the selected unit’s team color designation. This is a quick way to swap a mech to a different team color if you want to reorganize factions on the fly
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L462-L470)
.

Rename Unit: Select a unit and press Enter to prompt renaming its label, or double-click the unit’s name label on the map. Type a new callsign and press Enter to set it.

Remove Unit: Select a unit and press Delete key to remove it from the map (you will confirm via prompt). This deletes its data and cannot be undone (aside from re-importing or manual undo if immediate).

Initiative: In the right panel, click Roll All to assign initiative values to all mechs (displayed as a number under each mech)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L50-L58)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L62-L70)
. Use Next ▶ to highlight the next unit in turn (the current active unit’s initiative badge will glow). Clear resets all initiative (removes all badges)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L26-L34)
.

Dice Roller: Click 2d6 button in Dice Roller to roll two six-sided dice. The result appears in the panel.

GATOR Console: Click Open GATOR to open the GATOR attack calculator.

On To-Hit tab: fill Gunnery, Attacker Movement, Heat; Target TMM, Target state; Range, Woods, etc. It shows Target Number and success probability
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L150-L159)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L194-L203)
. Click Roll 2d6 to roll attack; result will show success/fail
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L350-L359)
.

On Damage tab: use Location (Front/Rear) for hit location
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L270-L278)
, Critical Check for crit roll
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L270-L278)
, and Cluster Roll for missile hits (set launcher size and mods first)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L280-L288)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L291-L299)
. Read results in the console output.

Close GATOR with the X button on its panel when done.

Record Sheets: Double-click a mech token to open its record sheet panel.

Update armor/internal values by typing in current values or checking off boxes.

Update heat by entering the current heat (the sheet might automatically apply sinks next turn, but track carefully).

Mark ammo depletion by reducing ammo counts for weapons.

Record critical hits by marking the affected slot/item (click or check it).

Edit pilot info as needed (name, skills) – note gunnery/piloting values on the sheet will affect GATOR if you use the Sheet’s data feed.

The sheet auto-saves after any input; you can close it (it slides away) and reopen anytime. It will remember all changes.

Flechs Sheets Dock: (Optional) Click P1 or P2 in Flechs Sheets section to open an embedded Flechs sheet browser for each player. If blank, click Open to launch the site externally. Use Flechs interface to find or load mech record sheets. (This is just for reference – not synced with the game state.)

Combat Workflow:

Move your units as desired (drag tokens, rotate to face).

Toggle LOS (L key) to check lines of sight between attacker and target. You can leave LOS on; it updates dynamically.

Determine range by toggling Measure (ruler icon) and dragging from attacker to target, or right-click drag between tokens.

Use GATOR: enter mods to get target number, then roll 2d6 in GATOR for each attack.

If hit, use GATOR’s Damage tab to get hit location and cluster results.

Open target’s sheet and apply damage: reduce armor/structure, mark crits, etc.

Mark heat and ammo on firing unit’s sheet as needed.

Proceed to next attack or end of phase.

Use initiative tracker for next turn’s order if needed, and repeat.

Keyboard Shortcuts Summary:

Arrow Keys: Pan map

Mouse Wheel / +/-: Zoom in/out

0 (zero): Re-center map view

F: Toggle fullscreen

Ctrl+Z / Ctrl+Y: Undo / Redo

L: Toggle Line-of-Sight visualization
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L460-L467)

N: Add a new mech (opens Add Mech form or focuses it) – Note: In some versions, N may not automatically open the panel; currently adding via panel is primary.
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L462-L470)

Q/E: Rotate selected unit 60° CCW/CW

[ ] (Bracket keys): Change selected unit’s team (color)

+ / -: Scale selected unit’s token size slightly up/down

Enter: When unit selected, open rename prompt (or if sheet open and a field selected, may commit text)

Delete: Remove selected unit

Ctrl+E (or top bar button): Export game state (JSON)

Ctrl+I: Import game state (JSON) – or use top bar import

(No built-in hotkey for Transmit or Uplink – those are manual click only for safety.)

Esc: (If applicable, might close an open modal like the help or sheet, though generally you close with X buttons.)

For a quick in-app guide, click the Help button (question mark icon) on the top bar. It will show a condensed version of controls in a popup (very similar to this cheat sheet)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L452-L460)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L462-L470)
. Use it anytime to recall a command.

Keep this cheat sheet handy as you play – with these controls, you’ll be able to fluidly operate the MSS:84 virtual tabletop. Good hunting, MechWarrior!