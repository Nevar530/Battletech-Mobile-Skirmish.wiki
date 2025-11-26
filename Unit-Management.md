Mech Management

With your map prepared, the next step is to add and manage your combat units. MSS:84 is designed to make adding BattleMechs (or other units) quick and flexible. Unit management happens in the Mechs & Utilities panel on the right side. Click the “Mech” button on the top bar to open it. This panel is organized into sections: Add Mech, Initiative, Dice Roller, GATOR, Flechs Sheets, and the Mech Roster list.

Adding Units Manually: In the Add Mech section at the top of the right panel, you’ll find fields to add a single mech:

Mech: Enter the unit’s model identifier or name. You can use the common shorthand (e.g., GRF-1N for a Griffin) or the full name (Griffin 1N). As you type, a dropdown may suggest matching models from the app’s internal database of mech data. Selecting a suggestion will ensure the mech’s stats are recognized.

Pilot: Optionally, enter a pilot name or callsign. This could be the pilot’s actual name or anything you want displayed.

Team: Choose a team designation from the dropdown (Alpha, Bravo, Clan, Merc). This is used to color-code the mech’s token base and helps differentiate sides. Typically, two-player games use Alpha vs. Bravo. Clan and Merc can be used for additional factions or scenarios with more than two sides. (Team colors are fixed – e.g., one team might appear with red ring, another blue, etc., ensuring each team’s units share a color scheme.)

Once the fields are set, click Add Mech. A new mech token will appear on the map, usually at the center of the view (you can then drag it to its starting position). The token’s label will show the mech’s name or model. If the mech model was recognized (matched to the internal data), the app will automatically load that unit’s record sheet data in the background
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L51-L55)
. This means all the mech’s stats – weapons, ammo, armor values, etc. – are stored and ready to use in the integrated sheet. You’ll also notice the token’s base is colored according to the Team you chose (for example, Team Alpha units might have a blue outline, Team Bravo red, etc., to distinguish them).

Tip: After adding, you can press Enter (or double-click the unit’s label on the map) to rename the token label if needed (perhaps to give it a custom callsign). The app by default shows a short model name on the token, but you can change it (e.g., to “Griffin #1”). The name you give here is cosmetic for identification and does not change the underlying mech data.

Importing from TRS:80 (Bulk Lance Import): MSS:84 integrates with TRS:80, the Technical Readout System, which is a separate app used for building lances and managing mech data. If you have a lance of mechs prepared in TRS:80, you can export it as a JSON file and then import that file into MSS:84 to instantly deploy all those units. To do this, click the Import button in the Mech Roster section (right panel). Select your TRS:80 JSON file when prompted. The app will then add all mechs from that file onto the map at once. Each imported mech comes with its full data (names, pilot skills, etc.) already filled in
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L22-L28)
. Team colors will also auto-assign if the JSON included team distinctions – for example, if in TRS:80 you marked some mechs as “Alpha” lance and others as “Bravo”, MSS:84 will put those on Team Alpha and Team Bravo respectively and color them accordingly
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L24-L28)
. This “pipeline” between TRS:80 and MSS:84 means you can do your force construction in TRS:80 and then battle in MSS:84 seamlessly, without re-entering unit stats.

After import, you may need to reposition the mechs on the map (they might all spawn at the center hex). Just drag each token to its starting hex. All the imported units will also appear in the Mech Roster list on the panel.

Mech Roster & Managing Units: The Mech Roster is a scrollable list showing all units currently on the map. Each entry typically displays the mech’s name/model and possibly pilot or other shorthand. This list is mainly for quick selection and for export/import purposes. You can click a mech in the roster to highlight/select it on the map (useful if you have many units and want to find one). There are also two small buttons: Export and Import in the roster header.

Export will save all current units (and their data) to a JSON file (a “force” file). This can serve as a saved army list or to transfer the exact mechs (with their current states if you wish) to someone else.

Import (as discussed) brings in mechs from a JSON. (Note: This import/export in the roster is for unit data, not the full map state. To save the entire game state including terrain and positions, use the top-bar JSON export.)

To remove a mech from play, select it (click its token so it’s active) and press the Delete key on your keyboard. You will be asked to confirm (in case of accidental press). Removing a mech will delete its token and remove it from the roster. (Be careful – this cannot be undone via Undo, since it also wipes the associated sheet data. Make sure you intend to completely eliminate the unit.)

Team Management: Teams in MSS:84 are mainly a labeling and coloring convenience – the app doesn’t enforce any team-specific rules, but it helps you visually organize allies vs enemies. The team names (Alpha, Bravo, Clan, Merc) are arbitrary labels; you can treat them as you like (House forces vs OpFor, etc.). The token ring colors associated are fixed in the app’s theme (for example, one team might be red, one blue, one purple, one yellow by default). All mechs on the same team will share the same color highlight on their token base and in the initiative tracker (making it easy to identify who’s on which side). If you need to change a mech’s team after adding, you currently would need to remove and re-add it under the new team – so plan team assignment when adding. (Or simply keep track mentally if you leave one on the “wrong” color.)

Initiative Tracking: The Initiative section in the right panel helps you simulate initiative rolls and turn order, if you want to use that part of the BattleTech rules. It has three buttons: Roll All, Clear, and Next ▶ along with a list. After you have added all units, you can click Roll All to roll a 2d6 initiative for each unit (this happens instantly, behind the scenes). The roster list below will populate with an ordered list of mechs according to their initiative rolls (highest to lowest by default). Each unit’s roll might also appear next to its name or on its token as a small number badge at the bottom
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L50-L59)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L62-L70)
. This gives you a quick turn order for the round. You can then use Next to cycle through the turn order: pressing Next will highlight which unit is currently acting (the next unit in the sequence gets marked, both in the list and by a subtle highlight on its token’s initiative badge)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L122-L130)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L133-L137)
. This is purely a tracker – it doesn’t enforce movement or anything, but helps you keep track of who goes next. At the end of a round, you might press Clear to reset (and then Roll All again for the new round’s initiative). Clear will reset any stored rolls and remove the badges from tokens
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L26-L34)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/script.js#L41-L48)
. Using the initiative tracker is optional but very handy for keeping the flow in order, especially in larger battles.

Dice Roller: Just below Initiative, there’s a simple Dice Roller tool. This has a button for a 2d6 roll. Clicking it will produce a result in the output field (the result is shown as a number, and it doesn’t affect anything else). This is useful for any miscellaneous rolls you might need (e.g., determining a random event, resolving a tie, etc.) outside of combat resolution.

GATOR Console: The right panel provides a button Open GATOR (just below the Dice Roller). GATOR is covered in depth in the Combat & Sheets section, but briefly: clicking Open GATOR will bring up the GATOR console overlay, which you can use to calculate to-hit numbers and resolve hit locations and criticals. The GATOR panel can be opened and closed as needed during play.

Integrated Record Sheets: Every mech in the game has an associated record sheet that the app maintains. When you added a mech (especially if it was recognized from the database or imported), the app created a digital record sheet for it behind the scenes – this includes the mech’s full stats: armor values, internal structure, weapons and ammo, heat sinks, etc. To open a mech’s sheet, just double-click on that mech’s token on the map. (Alternatively, you can press Enter when a mech is selected, which triggers renaming, but double-click is the sheet shortcut.) The sheet will slide into view as a panel on the left side of the screen by default, showing all the details in a classic BattleTech record sheet style.

On the sheet, you’ll see the mech’s name, variant, tonnage, etc., and tabs or sections for different parts: one for Armor/Internal status, one for Weapons & Equipment (and critical slots), and one for Pilot/Notes. Pilot information (name, callsign, faction, gunnery, piloting) can be edited directly on the sheet as well
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/sheet.js#L8-L16)
. You can adjust the current armor and internal structure values for each location as damage is taken, mark off ammo, record heat, and note any critical hits (the sheet provides checkboxes or indicators for system statuses). All changes you make on a mech’s sheet are saved automatically and even sync to your opponent if you’re playing online (so both see updated damage) – see Combat & Sheets for usage details. You can keep a sheet open while playing or open and close it as needed. The integrated sheets mean you don’t have to refer to paper or external references; everything for that unit is tracked in-app. (If you prefer external tracking, see Flechsheets Integration for an alternative.)

Finally, note that any changes in a mech’s status (armor boxes checked off, etc.) will persist in your browser’s storage and in any exported game state. If a mech is destroyed and you remove it, its data is gone; otherwise, it’s retained for the session.

Summary: Mech Management in MSS:84 centers on adding your forces and then keeping track of their stats. You have powerful import/export options to avoid data entry, a clear roster view for all units, and deep integration of unit stats through the record sheets. With your units deployed and this panel at your disposal, you’re ready to engage in combat and easily manage the nitty-gritty details of BattleTech gameplay.