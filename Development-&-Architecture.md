How the app works under the hood.

## Tech Summary

Static web app: HTML + CSS + vanilla JS (no framework).

Rendering: SVG layers (tiles, textures, tokens, overlays).

State: in-memory + optional local storage snapshot.

Sync: Firebase Firestore (anonymous auth, one room doc).

Offline: Service worker caches app/presets (PWA).

## Key Files

index.html — layout, UI shells, boot overlay.

style.css — theme, panels, toolbar, tokens.

script.js — engine: grid, tools, tokens, LOS/measure, I/O.

network.js — Uplink: join room, listen/apply state, transmit.

sw.js — cache rules for offline usage.

presets/* — community-extendable maps.

assets/mechs.json — mech ID/name suggestions.

gato.js — (optional) BT calculations sandbox (future tie-in).

## State Model

Tiles: terrain/height/cover per hex.

Tokens + mechMeta: positions + labels/pilots/teams.

History: undo/redo stacks (diff-style).

Serialize/Apply: export/import & Uplink use the same payload.

## Uplink Flow

Both enter same 3 words → room ID.

Listen to room doc; Transmit sends full snapshot.

Ignore self-echoes via sender UID; apply remote snapshots.

Next: [[FAQ / Troubleshooting]]