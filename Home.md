MSS:84 (Mobile Skirmish System) Wiki
Overview

MSS:84 is a browser-based hex-grid skirmish terminal for playing BattleTech tabletop battles on a digital map. It runs entirely in the web browser (Chrome, Firefox, Edge) with no installation or login required, and even works offline after the first load
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L5-L7)
. The app recreates classic BattleTech tactical combat on a hexagonal grid, handling movement, line-of-sight, damage tracking, and even networked play – all while preserving the pen-and-paper feel of the game
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L13-L15)
. Simply put: no physical dice or maps needed – just deploy your units and play, anywhere!

Key Features:

Hex Map Editor: Design and customize battlefields with editable terrain types, adjustable elevation levels, and cover (e.g. woods) on each hex. You can also place structures like buildings or walls, or load preset maps for quick setup.

Mech Tokens & Record Sheets: Add BattleMech units as tokens on the map, either manually or via import. Each unit has an integrated record sheet in-app that tracks its armor, internal structure, weapons ammo, heat level, critical hits, and pilot info
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L77-L81)
. Rotate units to set facing, move them by drag-and-drop, and manage their status just as you would on paper.

Tactical Tools: Toggle visual aids such as line-of-sight rays to check visibility, fire arcs, and range overlays to measure distances
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L57-L60)
. A built-in dice roller and the GATOR console (Gunnery/Attacker/Target/Obstacles/Result) handle attack rolls, hit locations, criticals, and missile clustering digitally, replacing physical dice rolls with transparent calculations
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L83-L89)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/modules/gator.js#L270-L278)
.

Online Play (Firebase Uplink): Play remotely with a friend by connecting to a shared room code. One player’s “Transmit” will send the entire game state to the other, synchronizing the board in real-time
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L63-L66)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L141-L147)
. No account needed – the app uses a secure cloud database in the background. (Voice chat or Discord is recommended alongside for coordination.)

Autosave & Offline Use: The game automatically saves your state locally whenever you place or move something, so you can refresh or return later and resume exactly where you left off. You can also export your battle as a JSON file, or even capture the map as an image. A built-in service worker caches the app so that all features work offline
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L70-L76)
.

MSS:84 is a fan-built project designed to be modular and extensible, but for the player it feels like a cohesive virtual game board. In the sections below, you’ll learn how to get started with creating a scenario, managing your units, resolving combat, and more.