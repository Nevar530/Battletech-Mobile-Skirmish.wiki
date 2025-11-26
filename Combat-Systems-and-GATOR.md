Combat & Sheets

Once units are on the field, MSS:84 provides tools to play out the battle: moving units, resolving attacks, and tracking damage and heat. This section explains how to use those features and the in-app record sheets during gameplay.

Movement and Facing: To move a unit, simply click and drag its token to a new hex. The app doesn’t enforce movement rules or ranges – you as players move the pieces as needed, just like miniatures on a physical map. When you pick up a token to drag, you’ll see a highlighted hex underneath it. Drop it on a new hex to reposition. If you want to rotate the unit’s facing (important for firing arcs), select the unit (click on it so it’s highlighted with a ring) and either press Q (rotate 60° left) or E (60° right) to turn it
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L52-L55)
. On touch devices or if you prefer, you can also use the small rotate buttons (⟲ and ⟳) that appear near a selected token – tap those to rotate. The facing of each mech is indicated by the direction of the front arc of its base or an arrow on the token. The app will also show a front arc overlay on the token (usually a wedge shape) so you can tell which hexsides are its front firing arc.

Movement distance is not automatically calculated, so you may want to count hexes as you drag or use the measuring tools for assistance. If using classic rules, you can announce how far a mech moved and apply the appropriate Target Movement Modifier; the GATOR tool has a quick selector for movement distance to apply the TMM in attack rolls (e.g., “moved 5 hexes” corresponds to a certain modifier).

Line of Sight (LOS): Determining line of sight is much easier with MSS:84. At any time, you can toggle LOS mode by clicking the eye icon on the top bar or pressing the L key. With LOS turned on, the app will draw a line-of-sight ray between the active unit and any potential target you hover or select, highlighting whether the path is clear or blocked. In fact, when multiple units are on the map, LOS mode may draw faint lines between all units to show who can see whom. The LOS calculation takes into account terrain elevation and structure heights: if a hill or building is in between two mechs and is taller than the intervening units, the LOS line will indicate it’s blocked (often turning red or not drawing through)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L35-L42)
. If LOS is clear, you’ll see a line connecting the units. This visual check is very handy for confirming if a target can be seen before declaring a shot. Keep in mind cover (like trees) might not outright block LOS in BattleTech rules, but they do impose modifiers; those you handle via cover rules rather than LOS blocking.

Measuring Ranges: MSS:84 offers a couple ways to measure distances:

The Measure Mode (rangefinder icon on top bar) when activated lets you manually measure between hexes. Click the ruler icon (it will highlight), then click and drag on the map from one point to another – a measurement line will appear showing the number of hexes distance
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L142-L150)
. This is useful for checking weapon ranges. You can measure from any hex to any hex.

Alternatively, even without toggling measure mode, you can right-click and drag from one unit to another to quickly measure the range between those two units
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L57-L60)
. A temporary line with a hex count might show up between them.

Distances measured are in hexes; you’ll use these to determine if a target is within Short, Medium, Long, or Extended range for your weapons. The GATOR console’s range bracket input can also be set based on what you measure (e.g., if 7 hexes apart, that’s Medium for a standard 6/12/18 weapon, so you’d select “Medium (+2)” in GATOR).

Firing and Attack Resolution: Combat in MSS:84 works much like on the tabletop, except you have digital aids:

Declare your attacks as normal (no app input needed for that step).

Use the GATOR Console to calculate hit numbers and resolve outcomes:

Click Open GATOR (in the right panel) to bring up the GATOR console overlay. It’s a panel that typically appears center screen. GATOR has two tabs at the top: To-Hit and Damage
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L138-L146)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L139-L143)
.

To-Hit Tab: This helps calculate the target number needed to hit a specific target with one attacker. On this tab, you’ll fill in:

Attacker section: Attacker’s Gunnery skill, how the attacker moved (Stationary/Walked/Ran/Jumped, which gives the appropriate modifier), and any heat-induced modifier for the attacker
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L148-L156)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L159-L167)
.

Target section: The target’s movement. You can either choose a preset number of hexes moved (there’s a dropdown for common movement rates which auto-fills a TMM) or directly input the target movement modifier (TMM). Also indicate target’s state: whether it’s Prone or in Partial Cover, etc., which add modifiers
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L170-L178)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L182-L190)
.

Range & Terrain section: Select the range bracket (Short/Medium/Long/Extreme) which adds the range modifier
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L194-L202)
, and specify any intervening terrain: number of Woods hexes between attacker and target, and whether the target’s hex has woods. These will add their respective modifiers (e.g., Heavy woods in target hex = +2)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L206-L214)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L215-L221)
.

Other Modifiers section: Various situational mods – Indirect Fire (+1 if yes), an input for any additional modifier (like night fighting, etc.), and an attacker Piloting Skill Roll (PSR) checkbox (this one is more for physical attacks; in gunnery it won’t apply to the to-hit number)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L230-L239)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L241-L249)
.

As you input all the factors, the Result section at the bottom will update the Target Number (TN) needed
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L252-L259)
. It also shows the probability of success (percentage chance on 2d6)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L254-L259)
. You can then click Roll 2d6 to simulate a dice roll for the attack
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L256-L264)
. The console will display the roll result and indicate success or failure (often by coloring the roll output green for success if the rolled number is >= TN, or red for failure)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L350-L359)
. This allows both players to see the result clearly.

If the attack hits, you then move to determining hit location and potential criticals, which is where the Damage tab comes in.

Damage (Hit Resolution) Tab: This part of GATOR helps with rolling hit locations on the target and checking for criticals, as well as resolving missile hits:

Use the Hit Location buttons: “Location (Front)” or “Location (Rear)” depending on the angle of attack (front or back of the target). Clicking the appropriate button will roll 2d6 and output the location (e.g., “roll 9 → Left Leg”)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L270-L278)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L271-L279)
. This tells you where the shot landed. The result will be displayed in the console.

If the attacking weapon was a critical-hit causing type (or it was, say, an ammo explosion or a through-armor critical check), click Critical Check. This will roll 2d6 and tell you how many critical slots (if any) are affected (e.g., “roll 12 → 3 criticals!” means a potential triple crit)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L271-L278)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L370-L373)
. You can then apply those critical hits accordingly on the target’s sheet.

For missile weapons, use the Missile Cluster section. Input the launcher size (e.g., 15 for an LRM-15) and choose the type (LRM or SRM – this matters because SRMs typically do 2 damage per missile hit)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L280-L288)
. You can also toggle any applicable mods: Artemis IV (+2 cluster roll), or any +1/+2 modifiers from special munitions, and Streak if it’s a Streak launcher (which, if the to-hit was successful, automatically hits with all missiles)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L290-L298)
. Then press Cluster Roll. The console will roll 2d6 (with mods) and output how many missiles hit out of the volley, as well as the resulting damage
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L280-L288)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L293-L301)
. For example, it might say “LRM-15: roll 7 adjusted to 9 → 9 missiles hit = 9 damage” (assuming 1 damage per missile for LRMs). If Streak is checked, it will simply report all missiles hit (since Streak launchers don’t roll on the table)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L291-L299)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L393-L401)
.

Using these tools, you can resolve an entire attack: calculate if it hits, determine location, roll any critical, and figure out missile hits.

After resolving an attack, you’ll apply the damage to the target unit’s sheet.

Tracking Damage on Record Sheets: The integrated mech Record Sheet is where you mark the damage and other status changes. Open the target mech’s sheet (if not already open) by double-clicking its token. On the sheet’s Armor tab, you’ll see all the locations (Head, Center Torso, Left Arm, etc.) with their current and max armor values, and similarly the internal structure (often labeled as “structure” or “internals” on the sheet)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/sheet.js#L32-L40)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/sheet.js#L122-L130)
. To mark damage, simply reduce the Current value for that location by the amount of damage taken. For example, if the Left Arm had 10 armor and takes 5 damage, you would change its current armor from 10 to 5. The sheet interface might have either number fields you can adjust or checkboxes/pips you click off – in MSS:84’s sheet, typically you enter the current armor remaining as a number (the max is shown but not editable). If a location’s armor is depleted and excess damage goes into internal structure, you’d do the same for the structure boxes.

Critical hits: On the sheet, go to the Equipment or Crits section (sometimes a tab labeled Equipment or similar). MSS:84’s sheet interface lists the components in each location (like the 8 critical slots of a torso) with their status. If a critical was rolled on, say, the Right Torso, you should randomly determine which slot(s) were hit (the app doesn’t automate the specific item, so you either roll separately or choose logically). Then you can mark that item as destroyed. The sheet likely has a way to mark a crit slot as “hit” or an item as destroyed – perhaps a checkbox next to the item or clicking the item will flag it. The data is stored so that a crit hit will persist (and if playing online, the other player will see that update on their side too).

Heat tracking: The sheet has a heat section where it shows current Heat and Heat Sinks. After firing weapons, you can increase the Current Heat on the mech’s sheet accordingly. For example, if the mech generated 8 heat and dissipated 4 (with 4 sinks), it net +4 heat – you’d set current heat to 4. The sheet may not auto-calculate that, so it’s up to you to adjust based on what was fired and heat sinks. If a mech overheats and suffers penalties, you can note that (the sheet has a field for heat effects or you can just remember to apply modifiers; GATOR’s “Heat Mod” field on the Attacker side is where you’d put any to-hit penalty from overheating for the next shot
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L162-L169)
).

Ammo tracking: When you fire a weapon that uses ammunition, go to the Weapons section of the sheet. The ammo for each weapon is listed (e.g., LRM-15 might show Ammo 16/16 if 16 shots remaining out of 16). Deduct the shots fired by lowering the current ammo count. For instance, if you fired an LRM-15 twice, reduce its ammo from 16 to 14. The sheet likely has an editable number for current ammo or checkboxes to tick off shots. Keeping ammo updated is important for longer games; the app does not automatically decrement ammo when you use GATOR – you must do it manually on the sheet.

Pilot hits and status: If the pilot takes damage (from a head hit or an ammo explosion, etc.), there isn’t a dedicated “pilot hits” tracker visible, but you can use the Pilot section on the sheet or the Notes. For example, in the Pilot section you might mark an injury by noting something or reducing an attribute if that’s how you track consciousness. The app does have an internal counter for pilot hits (the pilot data structure has a hits array), but to the user the easiest is to jot something in Notes like “Pilot 1 hit” or use the callsign or faction field temporarily. There is also a PSR (Piloting Skill Roll) helper in GATOR if a mech falls – but the actual piloting rolls (for fall, etc.) can be done using the dice roller or GATOR’s 2d6 if needed. If a pilot is incapacitated or mech destroyed, you would probably remove the mech from play (Delete the token) once appropriate.

Additional Combat Tools & Tips:

Firing Arcs & Turrets: The front firing arc of mechs is shown on their tokens. If using units with turrets (or vehicles), those aren’t separately modeled in tokens – you’d just treat turret rotation manually.

Physical Attacks: For physical combat (punches, kicks, charges), you can still use GATOR. The to-hit tab has options (attacker movement, etc.) and you can input any custom mods (like +difficulty for kicks if prone target, etc.). You’d roll to-hit and then use either the location roll (there are specific tables for physical attacks, which GATOR doesn’t specifically differentiate but you can handle: e.g., kicks always hit legs on a hit location roll of certain range). You’d then apply damage manually to the target’s sheet.

Turn Indicator: If you are using the initiative tracker and pressing Next to cycle turns, the app will highlight whose “turn” it is by glowing their initiative number on the token. This can be a helpful reminder of who is acting in complex scenarios.

Removing Wrecks: If a mech is destroyed, you might want to leave a marker. MSS:84 does not automatically leave a wreck icon, but one workaround is to not delete the mech immediately – perhaps rename it “Wreck” and leave it with 0 movement to mark difficult terrain. However, it may be easier to just remove it and remember the hex contains a wreck (the app won’t enforce terrain modifiers for wrecks anyway, so this is up to you).

Offline vs Online: All combat resolution can be done offline (even if you’re playing solo or hot-seat). If playing with a friend on a shared screen, just use the tools as above. If playing remotely via Uplink, all the aspects like moving tokens, marking sheets, etc. will sync when you transmit (more on that in Online Play). Both players can independently use GATOR and their sheets – GATOR results are not automatically sent to the opponent, it’s just a calculator, so you may need to communicate the rolls or trust each side to use GATOR fairly. Sheet updates, however, will propagate to both when transmitted, so both see the same damage state.

Using these systems, you can conduct a full BattleTech engagement. Move your mechs, shoot with them, and track the evolving damage and heat. MSS:84 streamlines the bookkeeping while leaving you in control of tactical decisions. It’s advisable to familiarize yourself with the GATOR console before a big game – after a couple of attack resolutions, you’ll find it significantly speeds up play by removing the need to flip through paper tables.