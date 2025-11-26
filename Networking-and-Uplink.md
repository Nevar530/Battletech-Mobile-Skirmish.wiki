# Networking and Uplink
*ComStar Interstellar Communications Division — Secure Tactical Sync Protocol (STSP-84)*

![Uplink Panel](images/uplink-panel.png)  
*Placeholder — Uplink dialog open with room code*

MSS:84 supports remote multiplayer through a lightweight, reliable system called **Uplink**.  
This lets you and another player (or several observers) share a battle **in real time**, with no server setup and no logins.

This page explains:
- What Uplink does  
- How to connect  
- When to transmit  
- Best practices  
- Troubleshooting  

---

# 1. What Uplink Does
Uplink uses Firebase to sync **game state JSON** between two or more browsers.

It transmits:
- Unit positions  
- Facing  
- Damage & record sheets  
- Heat  
- Structures  
- Terrain (if you export/import it)  
- Essentially: *everything shown on your map*

It does **not** transmit:
- Voice chat  
- Automation  
- Continuous real-time edits (sync is manual by design)  

Uplink is intentionally simple — reliable, small, and fast.

---

# 2. How to Connect to a Room

### Step 1 — Open Uplink
In the top bar, click **UPLINK**.

### Step 2 — Enter a Room Code
You’ll see a simple dialog:

Enter Room Code:
[ ember-orbit-fox ]
[ CONNECT ]


Room codes can be:
- Auto-generated (“word-word-word”)  
- Anything you agree on (“SteinerMarch22”)  
- Case-insensitive

### Step 3 — Connect
Press **CONNECT**.  
Do the same on the other device using the **same code**.

Once connected, you’ll see:
- Your role (P1, P2, etc.)  
- A connection indicator  
- Transmit button enabled

You are now linked.

---

# 3. Sending Game State (Transmit)
Uplink does **not** continuously sync.  
You choose when updates are sent.

### Press **TRANSMIT** to send:
- Entire battlefield  
- All unit data  
- All sheets  
- All structures  
- Current turn

The other player receives the full state instantly.

### Press Transmit:
- After all movement  
- After all attacks  
- After all records are updated  
- Whenever something meaningful changes  

Think of it as:
> **“End of Phase → Transmit → Continue.”**

---

# 4. What Happens When You Receive a Transmission
When your opponent transmits, MSS:84:
- Loads their updated state  
- Moves units to new positions  
- Updates sheets  
- Syncs heat, ammo, crits  
- Refreshes structures and terrain (if changed)

You’ll see all changes apply at once — no guessing.

---

# 5. Best Practices for Smooth Online Play

### **1. Communicate**
Use Discord, phone, or voice chat.  
Say things like:
- “Movement done — transmitting.”
- “Receiving — looks good.”
- “You’re up.”

### **2. Pick One Player as State Authority**
It helps if:
- One player handles most movement  
- One player handles most sheet updates  
(Especially for casual games)

### **3. Avoid simultaneous editing**
If both edit the same unit before syncing, the last Transmit wins.

Best approach:
P1 moves → Transmit
P2 moves → Transmit
Combat → Update Sheets (Wait for both players to update damage and heat)  → Transmit


### **4. Save Often**
Export the scenario occasionally during long games.

### **5. Keep Room Codes Unique**
Avoid simple room names like "test".  
Use something like:
- “ember-orbit-fox” (auto-generated)
- “skirmish31-jan”
- “trial-of-possession-d2”

---

# 6. Playing Locally (Offline)
If you’re on the same physical table:
- You do **not** need Uplink  
- Use one device as the main board  
- Or each player uses their own device independently

### MSS:84 works 100% offline
After first load:
- Map editing works  
- Sheets work  
- Dice roller works  
- GATOR works  
- Full games can run without internet  

Only Uplink requires connectivity.

---

# 7. Troubleshooting

### **Not syncing?**
- Check spelling of room code  
- Both players must be connected  
- Press **Transmit**  
- Make sure you’re online

### **Opponent’s changes not showing?**
They likely forgot to hit **Transmit**.

### **You lost connection?**
- Reopen Uplink  
- Re-enter the same room code  
- Ask opponent to Transmit once  
You’ll instantly sync back to current game state.

### **Slow syncing?**
Large maps with many structures can take 1–3 seconds.  
This is normal.

---

# 8. Security Note (Light)
Uplink uses:
- Volatile room codes  
- No accounts  
- No saved cloud data after session ends  
- No personal data  

ComStar officially notes:
> *“While not suitable for transmitting state secrets, Uplink is secure enough for recreational or training skirmishes.”*

---

# Where to Next?
**← [Combat Systems & GATOR](Combat-Systems-and-GATOR)**  
Attack resolution, modifiers, and heat.

**← [Unit Management](Unit-Management)**  
If you need to adjust pilots, sheets, or teams.

**Back to:**  
**→ [Home / Overview](Home-Overview)**

---

# Image Checklist (Page 6)
Capture and save:

- `images/uplink-panel.png` — Uplink dialog open with a room code  
- `images/combat-overview.png` — (already listed on previous page, optional reuse)  

---

*ComStar thanks you for maintaining operational sync integrity across the HPG grid.*
