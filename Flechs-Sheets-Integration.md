# Flechs Sheets Integration

![Flechs dock panels](images/wiki/flechs-docks.png)  
*Left = P1 dock open. Right = P2 dock open. Flechs Sheets embedded inside MSS:84.*

Some players prefer the **classic, paper-style BattleTech record sheets**—the kind with armor bubbles, internal structures, and crit boxes laid out just like the printed TRO sheets.

MSS:84’s built-in digital record sheets cover every gameplay need, but if you want that traditional feel, the app includes optional, side-by-side support for **Flechs Sheets** (a separate fan-made project at <https://sheets.flechs.net/>).

This feature lets you keep full-sized Flechs sheets **docked inside MSS:84**, turning your screen into a hybrid digital tabletop + physical-style sheet workspace.

---

## 1. Opening Flechs Panels (P1 / P2)

![Flechs buttons in the Mech panel](images/wiki/flechs-buttons.png)

In the **Mechs & Utilities** panel (right-side):

- Scroll to **Flechs Sheets**
- You’ll see two buttons:
  - **P1** → Opens the Player 1 Flechs dock (left side)
  - **P2** → Opens the Player 2 Flechs dock (right side)

Clicking either button slides out a vertical dock containing:

- A small header bar
- An embedded iframe where Flechs Sheets loads

Each dock is independent:

- You can open **both** at once (P1 left, P2 right)
- You can close one without affecting the other

This layout is great for scenarios like:

- P1 has their sheet always visible on the left  
- P2 has theirs on the right  
- The map remains centered between them

---

## 2. The Dock Header: Home / Open / Close

![Flechs header controls](images/wiki/flechs-header.png)

Each Flechs dock includes these controls:

### **Home**
Loads the Flechs homepage inside the dock.  
Useful if you’ve browsed deep into the site and want to jump back.

### **Open**
Opens the current Flechs page in a **separate browser tab**.  
Use this if:

- Your browser blocks the embed,
- The panel loads blank,
- Or you want a larger workspace.

### **Close (✕)**
Collapses the dock and frees up screen space.

You can always reopen the dock by pressing **P1** or **P2** again.

---

## 3. Using Flechs Sheets Inside MSS:84

![A loaded Flechs sheet inside the dock](images/wiki/flechs-loaded.png)

Once Flechs loads inside the docking panel, it works just like using it directly on the site:

- Use the Flechs search bar  
  (e.g., type **“GRF-1N Griffin”** or **“Shadow Hawk SHD-2H”**)
- Click into any unit sheet
- Interact with the sheet:
  - Click armor bubbles  
  - Mark internal damage  
  - Track ammo  
  - View crit slots  
  - Switch tech base or variants  
  - Scroll the sheet freely

### Important:
**Flechs Sheets do NOT sync with MSS:84’s internal sheets.**

They are **fully separate systems**:

| Action | Integrated MSS:84 record sheet | Flechs sheet |
|--------|-------------------------------|---------------|
| Mark armor damage | ✔ Syncs & saves | ❌ Does not sync |
| Syncs over Uplink | ✔ Yes | ❌ No |
| Autosaves locally | ✔ Yes | ❌ No |
| Looks like classic paper sheet | ⚠️ Partially | ✔ Perfect reproduction |

Most players use Flechs for:

- Aesthetic nostalgia  
- A larger / more detailed sheet view  
- Having two sheets open while the map stays centered  
- Running MSS:84 on one side and Flechs on another monitor

Think of Flechs as your **paper clipboard**, while MSS:84 is the active game engine.

---

## 4. Typical Player Workflows

### **A. Classic Sheets + Digital Gameplay**
- Use Flechs purely for the classic visuals
- Use MSS:84’s built-in sheets for actual tracking
- Transmit ensures both sides stay synced

### **B. True Manual Mode**
- Ignore MSS:84 digital sheets
- Track **everything** in Flechs manually
- Use the app only for positioning + LOS + GATOR

### **C. Dual-Sheet Hybrid**
- Flechs = big, readable “reference sheet”
- MSS:84 sheet = authoritative synced sheet  
  (especially important for online play)

---

## 5. Troubleshooting: Blank Panels or Blocked Embeds

![Blank embed message](images/wiki/flechs-blank.png)

Some browsers (especially Chrome hardened builds) will block external sites from loading inside an iframe.

You might see:

- A blank panel  
- A security message  
- A note inside the panel telling you embedding failed

If this happens:

1. Click **Open** in the dock header  
2. Flechs Sheets will open normally in a new browser tab  
3. Use that alongside your MSS:84 session

There is no workaround if the browser enforces the block—this depends entirely on the browser and Flechs site configuration.

---

## 6. Layout & Screen Management

![Dual Flechs panels with map centered](images/wiki/flechs-both-panels.png)

You can:

- Open **P1** dock only  
- Open **P2** dock only  
- **Open both at the same time** (map adjusts dynamically)
- Close either panel at any time

The layout is flexible:

- On large monitors → both panels + map comfortably  
- On laptops → consider opening Flechs in a separate tab instead

---

## 7. Credits & Notes

Flechs Sheets is **not** part of MSS:84.  
It is a completely separate project created by **BisonAIs**.

MSS:84 simply embeds the site when possible and exposes convenient docking panels.

For official Flechs info:  
<https://sheets.flechs.net/>

The dock headers inside MSS:84 display a small attribution acknowledging the Flechs project, its branding, and its creators.  
See **[[Credits and Licensing]]** for full details.

---

## 8. Summary

- MSS:84 provides optional P1/P2 docking panels for **Flechs Sheets**.
- These act like having **paper sheets** at your command station.
- Flechs and MSS:84 sheets are **not connected**—you update each separately.
- Embeds may be blocked; use **Open** to launch Flechs in a new tab.
- Ideal for players who want a classic record sheet experience with a modern digital battlefield.

When you're ready to learn how the internal sheets work, continue to:  
➡️ **[[Digital Record Sheets]]**
