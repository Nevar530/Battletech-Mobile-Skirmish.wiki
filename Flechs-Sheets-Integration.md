Flechsheets Integration

For players who prefer or are used to the detailed aesthetic of full paper record sheets, MSS:84 includes an optional integration with Flechs Sheets. Flechs Sheets (available at sheets.flechs.net) is a fan-made online tool by BisonAIs that provides interactive BattleTech record sheets. In MSS:84, you can embed Flechs Sheets in side-by-side panels within the app, effectively having traditional record sheets visible alongside your digital map.

Opening Flechs Sheets Panels: On the right-side panel (Mechs & Utilities), scroll to find the Flechs Sheets section. You’ll see two small buttons: P1 and P2. These correspond to two docking panels – one for Player 1 and one for Player 2 (this is useful if two players each want to see their own sheets on their side of the screen, mimicking each having their own record sheet area). Click P1 to open the Player1 Flechs dock on the left side of the screen; click P2 to open the Player2 dock on the right side. Initially, the dock will appear as a vertical panel labeled P1 or P2 with an empty embedded frame.

When a Flechs dock opens for the first time, MSS:84 will load the Flechs Sheets website inside an iframe. (If the panel stays blank or is blocked, see below.) You’ll notice at the top of each dock panel there are controls: a Home button, an Open button, and a Close (✕) button
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L474-L482)
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L486-L494)
.

Home will navigate the embedded frame to the Flechs Sheets home page (useful if you’ve browsed elsewhere and want to return).

Open will open the current Flechs Sheets page in a new browser tab. This is a fallback in case the embedding is blocked by the browser’s security – clicking “Open” will launch the sheets.flechs.net page externally.

Close will collapse that dock panel (you can reopen it by clicking P1/P2 again).

Using Flechs Sheets: Once the Flechs interface loads, you can use it as if you had navigated to the site directly. Typically, you might use Flechs Sheets to search for a specific mech’s sheet or load one from your Flechs profile if you have saved units. For example, you can use the Flechs search to pull up a “Griffin GRF-1N” sheet. The sheet will then display in the dock, showing the classic record sheet layout (with armor bubbles, internal structure, critical slots, etc.) fully interactive.

Important: The Flechs Sheets integration is not synchronized with MSS:84’s internal data – it’s essentially like having a separate record sheet open. Marking off armor on a Flechs sheet will not auto-mark it on the MSS:84 integrated sheet, and vice versa. The two are independent. This feature is intended for players who want the visual feel of the original record sheets or who perhaps trust themselves to manually mirror the data. You can use Flechs Sheets as a reference or even as the primary tracking method, but remember to keep the integrated sheet updated for consistency, especially if you are playing online (since only MSS:84’s integrated sheets sync via Transmit).

Some players might use Flechs panels just to have a larger, perhaps more legible sheet view (especially if you have a second monitor or a large screen, you could have one panel showing your mech’s sheet and the other your opponent’s, for instance). It adds an “analog feel” as the README says
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/README.md#L90-L94)
 – like having a paper sheet at the side of your digital board.

Troubleshooting Embeds: Modern browsers often restrict third-party site embedding. If you click P1 and nothing loads, or it stays blank with a message, use the Open button in that dock’s header. That will open the Flechs Sheets site in a new tab, where you can use it normally (perhaps side-by-side with the MSS:84 tab). The dock panel itself will likely show a hint like “If blank, your browser blocked embedding. Click Open.”
[GitHub](https://github.com/Nevar530/Battletech-Mobile-Skirmish/blob/44b1b27be39ee5211d43cc855d0365a398272989/index.html#L480-L488)
. This is normal for certain browsers or if Flechs site doesn’t allow being iframed.

If the embed works, you might still need to log into Flechs if you want to access your saved sheets (that login is separate and done within the embedded frame if needed). Alternatively, you can use Flechs without logging in by searching for unit sheets.

Closing and Layout: You can open both P1 and P2 docks simultaneously if you want two sheets visible (one on left, one on right). The main map will resize accordingly (it will still be center stage between the docks). If you want to hide them to get more map space, click the Close (✕) on each dock or the P1/P2 buttons again.

The integration is completely optional. MSS:84’s own integrated sheets are fully capable of tracking everything. Using Flechs is essentially for personal preference or redundancy. Some players like to use Flechs as a verification or because they trust its data display; others might use it to show an opponent their sheet in a separate call/screen share. In any case, MSS:84 providing an embedded browser for Flechs is a convenience, keeping everything in one window if possible.

Credit: Flechs Sheets is a separate fan project by BisonAIs, and MSS:84 simply embeds it for convenience. The Flechs logo and name appear in the panel when open, acknowledging its source. (See Contributions & Licensing for more credits.)