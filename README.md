<picture>
  <source media="(prefers-color-scheme: dark)" srcset="icon.png">
  <img src="icon-light.png" alt="Rusty Dig icon: a shovel with Ferris the crab" width="230" align="left">
</picture>

### Rusty Dig

**A macro for DIG, the Roblox experience created by WoozyNate.** Written in Rust, for Windows.

It digs, plays the minigame, sells and chisels for you, with a small status strip over the game and an overlay that shows what it sees.

**[Download the latest version](https://github.com/Jhdrs/rusty-dig/releases/latest)**

<br clear="left">

> **Rusty Dig is now feature complete.** DIG is no longer receiving updates, so no new features are planned. Fixes may still be released when a Roblox update breaks something, or for performance and stability problems. Thank you to everyone who used it and helped test it.

## What it does

- **Dig:** digs in the area you mark, or turning in place, and plays the minigame.
- **Passive:** you move and dig, and it only plays the minigame.
- **Chisel:** chisels a charm until it has the stats you want.
- **Auto Sell:** with the gamepass, or at a Merchant by the path you show it.
- **Player guard:** stops digging while another player is near.
- **Around the digging:** Auto favorite, Gear swap, Auto Totem, Auto Horn, and a filter to dig only the rarities you choose.
- **Overlay:** your area, the holes around it, the players nearby and the rare craters, drawn over the game and on its map. Hold F3 to see only one part of it.
- **System tray:** hide the program next to the Windows clock. From there, Silent Passive Mode plays only the minigame, with nothing on the screen.
- **History:** what your runs did in the last 30 days.
- **Discord:** if you want, messages in your own channel: how the session goes, Secrets, reconnections and problems.
- **Efficiency:** uses as little of the PC as it can.

## How to use

1. Download the ZIP, extract it to a folder of its own and open `dig.exe`.
2. Open DIG and take your shovel out.
3. Optional: press F4 and drag over a piece of free ground to mark your area.
4. Press F1 to start, and F1 again to stop.

| Key | What it does |
|---|---|
| F1 | Start or stop |
| F3 | Show or hide the overlay |
| F3, held | Next overlay mode: Only Area, Only Players, Only Server, Only Minigame, and back to normal |
| F3, twice | In Only Players, show the players only on the map, or everywhere again |
| F4 | Mark the area (Esc cancels) |
| F5 | Clear the area |
| F6 | Start or finish recording the path to the Merchant |
| F8 | Quit |

Windows may warn that it does not know the program, because it has no paid Windows certificate. You can check the download yourself: see [SECURITY.md](SECURITY.md).

## Privacy

- It collects nothing about you: no telemetry, no accounts, no identifiers.
- Its logs and its history stay on your PC and are deleted after 30 days. They include the names of the players that came near you in the game. **Share logs**, in Settings > Info, puts the logs in a ZIP in your Downloads folder, and sends it nowhere: that is up to you.
- On your keyboard it looks only for its own keys, the ones above and Esc. To stay in the server, Windows tells it only when you last used your keyboard or mouse, never what you pressed.
- It connects to GitHub, only for updates: once each time it opens, to look for a new version, and when you press **Check for updates** or **Install**. The first time you open it, it does not connect, so you can turn the look at opening off before it ever happens.
- To turn it off: Settings > Info > **Look for updates when it opens**. Then it connects to GitHub only when you press a button.
- It connects to Discord only if you add your own webhook in Settings > Discord, to send the messages you choose there. They have no names: not yours, not other players', not the server's.
- It connects to nothing else. Both sites see your IP address, as any website does.

## Safe updates

Every release is signed with a key that is kept off GitHub. A download arrow at the top of the window tells you when there is a new version. The program installs it only if you accept it and the signature is valid, and it keeps the version you had if the new one does not start.

**Check files**, in Settings > Info, tells whether your copy is exactly the one that was signed. To check a download without trusting the program, follow the steps in [SECURITY.md](SECURITY.md).

## Please note

Rusty Dig is a fan project. It is not made, endorsed or supported by WoozyNate or Roblox. Using macros may go against the rules of Roblox or of the game: you use it at your own risk.

This repository holds the releases. The source code is not public.
