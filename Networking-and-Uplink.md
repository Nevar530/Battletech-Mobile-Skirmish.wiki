# Networking and Uplink

![Uplink panel and status](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/uplink/transmit-button.png)  
*The UPLINK dialog with room code, player name, and status pill.*

MSS:84 includes a built-in **Firebase Uplink** system so you can play BattleTech remotely with a friend—no server setup, no accounts, just a shared room code.

It works like a **turn-based snapshot sync**:

- You both join the same **room code**
- One player hits **Transmit** to send the entire game state
- The other player’s board updates to match

Think “play-by-email,” but live on an interactive tabletop.

---

## 1. Joining a Room

![Join room dialog](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/uplink/join-room.png)

1. Click **UPLINK** on the top bar.  
2. The first time this session, you’ll be prompted for:
   - **Room Code** – a shared identifier
   - **Your Name** – how you show up to others

### Room Code

- Can be **any text**, but unique is better.
- The app suggests a friendly “three-word” style (e.g., `ember-orbit-fox`).
- You can use something like `red-planet-axeman` if you prefer.
- Not case sensitive.

Both players **must enter the exact same code**.

### Player Name

- Enter a short name/handle (e.g., `Adam`, `P1`, `ClanWarden`).
- This name tags your transmissions and appears in the net status pill.
- If left blank, MSS:84 will use a default.

After you confirm:

- You’ll see a message like `Joined room: red-planet-axeman`.
- The network status pill in the top bar flips from **OFFLINE** to **ONLINE** and shows your name.

Your opponent repeats the same steps on their device. At this point, you’re sharing a room—but **your boards are still independent** until someone transmits.

---

## 2. Transmitting Game State

![Transmit button and flow](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/uplink/transmit-button.png)  
*One player builds the scenario, then Transmits to sync the other side.*

Once everyone is in the room:

1. Decide who is the **host** for the initial setup:
   - Builds the map
   - Adds mechs
   - Sets sheets/initiative as needed
2. The host clicks **TRANSMIT** on the top bar.

Transmit sends a **full snapshot** of the current game:

- Map, terrain, structures
- All units and their positions
- All record sheet data (damage, ammo, heat, etc.)
- Initiative, labels, and other state

On the receiving side:

- The map and tokens update to match the sender.
- A small banner confirms a sync was received from `[Name]`.
- The status pill shows info like:  
  `ONLINE [3] : 5s : // P2`  
  Meaning: online, 3 sends from you, last update from P2, 5 seconds ago.

From now on, you’re in step. The trick is **when** to transmit.

---

## 3. Turn Flow and Transmit Rhythm

![Online turn flow diagram](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/uplink/status-pill.png)

Because both sides can technically move anything, it’s important to agree on a rhythm:

- **One commander at a time** edits the board.
- That player hits **Transmit** after their actions.
- The other player waits, then takes their turn and transmits back.

A common pattern:

1. **Host (Player 1)**:
   - Moves all units / resolves attacks.
   - Updates sheets.
   - Clicks **Transmit**.

2. **Remote (Player 2)**:
   - Watches the changes arrive.
   - Executes their movement and attacks.
   - Updates sheets.
   - Clicks **Transmit**.

Repeat this for each turn/phase.

You can also:

- **Transmit after Initiative** so both see the same turn order.
- Transmit mid-turn in massive battles (e.g., after each lance) if you want a finer sync.

There is an internal **TurnLock** concept in the code, but from the user side it’s mostly **honor system**: agree who’s “active” and stick to it.

---

## 4. Receiving Updates

![Sync received banner](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/uplink/recieve-banner.png)

When your opponent hits **Transmit**, you don’t have to do anything:

- MSS:84 automatically downloads the snapshot.
- Your tokens slide to new positions, sheets update, etc.
- A small toast/banner appears:  
  `Sync received from [Name]`.
- The net status pill updates with:
  - Total sends
  - Time since last sync
  - Last sender’s name
- The pill will glow/green briefly when the update is fresh.

If you don’t see changes when expected:

- Ask your opponent if they actually clicked **Transmit**.
- If needed, have them press Transmit again.

---

## 5. Sheet Sync and Damage Tracking

![Chat](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/uplink/sync-indicator.png)  
*Chat interface.*

Transmit doesn’t just move tokens—it syncs **record sheets** too.

Example pattern:

- Player 1 hits Player 2’s mech.
- **Owner** of that mech (you decide who) opens the sheet and applies damage:
  - Update armor/internals
  - Adjust ammo and heat
- That player presses **Transmit**.
- On the other side, the sheet for that mech updates to match.

Best practices:

- Let the **owner of the mech** mark their own damage and heat.
- Or designate a single **“combat scribe”** to track all sheets.
- Avoid both people editing the same sheet before a transmit; last snapshot wins.

Because sheets are part of the snapshot, full game exports will also capture all ongoing damage and status.

---

## 6. Etiquette for Smooth Online Play

![Two-player online etiquette](https://raw.githubusercontent.com/Nevar530/Battletech-Mobile-Skirmish/main/images/wiki/net-etiquette.png)

A few simple habits make online play painless:

### One Commander at a Time

- Only one player should:
  - Move units
  - Edit sheets
  - Change map state  
  …until they Transmit.
- Other players can:
  - Look around
  - Open sheets to view
  - Use their local GATOR for math

### Use Distinct Names

- Use different player names (`P1`, `P2`, `Adam`, `Rival`) when joining.
- These show up in:
  - Status pill (last sender)
  - Sync banners
- It makes it obvious whose turn just resolved.

### Transmit Often Enough

- Minimum: once per **complete player turn** (movement + fire).
- Optional: extra transmits:
  - After initiative
  - After big phases (e.g., volleys of fire)
- More transmits don’t hurt—each one simply overwrites the last known state.

---

## 7. Connection Issues and Recovery

If something goes sideways:

- **Transmit fails?**  
  - Try clicking **Transmit** again.
  - Ensure your internet is up.

- **Opponent doesn’t see your changes?**  
  - Confirm they’re in the same room code.
  - Ask them to reload MSS:84 and **rejoin** the room.
  - Then you Transmit again to push the latest state.

- **Browser closed or refresh?**  
  - MSS:84 autosaves locally.
  - Reopen the app, re-join the room, and someone Transmits to re-sync.

It’s also smart to occasionally use the **top-bar Export** to save a backup JSON of the full game.

---

## 8. Multiple Participants and Spectators

Technically, more than two clients can join the same room:

- Extra people will receive any **Transmit** updates.
- All of them **could** edit the board—so make sure only the real players do.

If you want a spectator:

- Have them join the room for a “live stream” of the battle.
- Ask them not to move anything or transmit.
- They’ll see the game update whenever the players sync.

---

## 9. Voice Chat and Coordination

MSS:84 intentionally does **not** include built-in voice/text chat.  
The expectation is:

- You’ll be on **Discord**, a phone call, or another voice platform.
- You’ll say things like:
  - “I’m done with movement, transmitting now.”
  - “Ready for your turn; go ahead and move and then sync.”

The app handles the board; you handle the conversation.

---

## 10. Ending a Session

There’s no special “exit room” button:

- To stop, just **close the tab** or navigate away.
- You can also join a different code in UPLINK if you want to “switch tables.”
- The last snapshot for a room remains in the cloud, but it’s not publicly discoverable.

When you come back to a long-running game:

1. Open MSS:84.
2. Join the **same room code**.
3. Have one player **Transmit** the current save state (from local or an imported JSON).
4. Resume play.

---

## 11. Summary

- **UPLINK** connects you to a shared room via code + name.
- **TRANSMIT** sends the full game snapshot: map, units, sheets.
- Only one player should edit at a time; transmit at the end of your turn.
- Record sheet changes travel with each snapshot.
- Voice chat + UPLINK turns MSS:84 into a fully functional **remote BattleTech tabletop**.

Once you’re comfortable with networking, you can reference:

- **[[MSS:84 — Quick Reference Cheat Sheet]]** for a fast reminder of Uplink steps.
