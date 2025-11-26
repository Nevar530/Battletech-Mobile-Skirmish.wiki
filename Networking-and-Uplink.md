Online Play (Firebase Uplink)

MSS:84 offers a way to play your game in real-time with a remote opponent using the Firebase Uplink feature. This allows two (or more) players to synchronize their game state over the internet without any server setup on your part. It uses Google Firebase Firestore under the hood to pass data. Here’s how to use the Uplink for online play:

Joining a Room: On the top bar of the app, click the UPLINK button. The first time you click it in a session, it will prompt you to enter a room code. A room code is simply an identifier for your game session – you and your opponent will use the same code to connect to each other
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L607-L615)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L617-L620)
. The code can be anything, but the app suggests using three random words for uniqueness (for example, the prompt shows an example like "ember orbit fox"). You can make up your own combination (e.g., “red-planet-axeman”) – it’s not case sensitive. Type in a code and confirm. Next, the app will ask for Your name – enter a short name or handle that will identify you as a player (this is the name that will tag your transmissions so the other person knows who sent a given update)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L607-L615)
. If you leave it blank, it will default to something like “Player” or use your last used name.

Once you input these, MSS:84 will connect to the room. If successful, you’ll see an alert “Joined room: [room-code]”
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L617-L620)
. The top bar will also update the status pill indicator to show that you’re online (it toggles from “OFFLINE” to “ONLINE”) and will show your chosen player name (P1, P2, or your custom name).

Your opponent (or collaborators) should perform the same steps: they launch MSS:84 on their device, click UPLINK, enter the exact same room code, and enter their name. When they join, you won’t immediately see their units or anything – because initially each of you has your own local state. This is where Transmit comes in.

Transmitting Game State: After both sides are in the room, decide who will set up the initial scenario. Usually one person hosts the game (perhaps one person created the map and added units). That person will then send the game state to the other. To do this, press the TRANSMIT button on the top bar. “Transmit” takes your entire current game (map, mechs, all their statuses) and uploads it to the shared room, where it will then apply to the other player’s app almost instantly
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L63-L67)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L141-L148)
. In practical terms, when you hit Transmit, your opponent will suddenly see the map you built, all the mechs you placed, etc., appear on their side exactly as you have them.

From that point on, you are in sync. It’s important to coordinate turns now. Only one player should make changes at a time (to avoid both moving units at once and causing confusion or conflicts). A common way to play is like a play-by-email or “I-go/you-go”: one player (say Player 1) will move their units and conduct fire for the turn while Player 2 watches (over voice chat, perhaps). When Player 1 is done with their turn, they click Transmit. Now Player 2’s side receives those moves (their app updates the board state). The status pill in the top bar will show a brief message or highlight indicating it received a state from Player 1
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L631-L639)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L632-L640)
. Now it’s Player 2’s turn – they move their mechs on their side. When finished, Player 2 hits Transmit, and Player 1’s side receives the update.

Effectively, each Transmit sends a snapshot of the entire game state. The app merges it in on the other side, replacing positions, updated sheet info, etc. The Transmit button can (and should) be used after each phase or turn to keep both players in lockstep
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L141-L148)
. It’s up to you how often to transmit; at minimum, you’d do it after each player finishes their movement and attacks for the turn. Some players also transmit after rolling initiative, so both can see the turn order (since initiative rolls and highlights are part of the state). If using the record sheets during the shooting phase (marking damage), that will also sync on Transmit.

Receiving Updates: When your opponent transmits, you don’t have to press anything – your app will automatically receive and apply the update. You will likely notice the map or tokens move as if ghost-operated. The status pill at the top will update to show who the last sender was and how long ago the snapshot was received. For example, it might display something like: ONLINE [3] : 5s : // P2, meaning you are online, 3 transmissions have happened from your side, last update was 5 seconds ago from player P2 (your opponent). If an update comes in within the last ~30 seconds, the pill might even glow green to indicate freshness. This indicator helps confirm that you got your opponent’s latest moves.

Etiquette and Tips for Smooth Online Play:

One Commander at a Time: Since both of you technically have full control of the board, it’s important not to move units at the same time. Decide on a turn structure. Typically, alternate phases – e.g., during your turn, the opponent shouldn’t touch anything (except maybe to open sheets and follow along), until you hit Transmit. The app does have an internal concept called “TurnLock” which can enforce a turn order by locking the interface for the non-active player, but it’s not very obvious on the UI – so the honor system works fine. Communicate over voice or chat to coordinate whose turn it is.

Use Distinct Names: When prompted for a name on joining the room, use different names or player labels from your opponent (like one uses “P1” and the other “P2”, or your actual names). These show up in the status banner and help avoid confusion. The player name is also stored so that if you send a snapshot, the opponent’s app can display “sender: [Name]” in a small banner – MSS:84 shows a brief on-screen confirmation of who sent the data
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L631-L639)
. This is useful if, say, multiple spectators were in a room (though it’s generally for two players).

Sync Frequency: Transmitting after each turn (each player’s complete movement/fire resolution) is strongly recommended
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L141-L148)
. You can transmit more often if needed (it doesn’t hurt anything to send multiple times; the last send just overwrites state). If a lot is happening (say a really large battle), you might even transmit mid-turn after moving one lance, etc., but usually that’s not needed. Keep in mind the Transmit only sends the state one-way; there isn’t a continuous live sync (to avoid conflicts). So make sure to always Transmit at the end of your actions so the other side is up to date.

Editing Sheets: One great feature of the network play is that not only positions but record sheet changes sync as well. For example, if you mark off armor on your side (after your opponent hits you), and then hit Transmit, your opponent’s app will update that mech’s sheet with the damage you recorded. That way both players have consistent info. This works best if only one of you edits a given sheet at a time. To avoid overlap, generally the owner of the mech should mark the damage on their sheet when they take a hit (then transmit), so it updates for the other. Or one person volunteers to be the “scribe” for all damage. Either approach works – just communicate who will do the bookkeeping.

Connection Issues: If for some reason a transmit fails (you get an alert that send failed, or the other doesn’t see changes), you can always try pressing Transmit again. As long as both are in the room, the code will keep trying. If one of you accidentally closes or refreshes the page, don’t panic – the game state on that side is saved locally. Have them re-open MSS:84, re-join the same room code, and then you (or they) transmit the last known good state to sync back up. It’s a good idea to periodically export the game to JSON as a backup in case a reconnect is needed.

Multiple Participants: The room system can technically allow more than two people to join the same room code (e.g., spectators). However, it’s primarily designed for two-player use and the transmit is manual. Extra participants would all receive the transmitted state as well. If you do have a spectator, advise them not to touch the board. Only the designated players should move or transmit. Spectators would simply see updates when either player transmits.

Voice Communication: The app doesn’t have built-in voice or chat. It’s highly recommended to be on a call (Discord, etc.) with your opponent. This makes coordinating when to transmit and discussing the game much easier (and more fun). You can call out “I’m done with my turn, transmitting now,” for instance.

Ending the Session: There’s no formal “leave room” button (aside from closing the page). If you’re finished playing, you can just close the browser or click Uplink again and maybe join a blank code to disconnect. The room data on the server isn’t sensitive – it’s just the last state. You might consider using somewhat unique room codes, though, not something guessable, so random people don’t stumble in (unlikely, as it’s not advertised).

Sync Banner: After a Transmit, MSS:84 might show a small banner or popup confirming “Transmit Complete” or similar, and on the receiver’s side a banner “Sync received from [Name]”. These are just visual acknowledgments. Also, the net status pill on the top bar will update the count of sends and the time. A green light indicates recent activity (within 30 seconds)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L643-L651)
. If it goes gray, it just means no new data in a while.

Overall, the online feature turns MSS:84 into a virtual tabletop, letting two players interact with the same map. While it’s not a fully simultaneous “live” sync (it won’t update until you press Transmit), in practice this keeps things orderly and is very bandwidth-light. It feels a bit like play-by-email but in real time with an interactive board – you take your turn, then send it. With good communication, it flows naturally.

Enjoy your remote game and may your aim be true! Just don’t forget to hit Transmit at the end of your turn.

(For any connectivity errors: ensure both players have a stable internet connection. If a room join fails, try a different room code – there’s no server browser, but it’s possible (though very rare) someone else randomly picked the same code at the same time. The alert on failure will let you know if join didn’t succeed.)