---
title: FAQ and known issues
---

# FAQ and known issues

### macOS says the app "cannot be opened" or "is damaged"

The Mac build is signed and notarized by Apple, so this should not happen. If it does (for example, the archive was unpacked by a third-party tool), open **System Settings → Privacy & Security**, scroll down and press **Open Anyway** next to Strandline, then start the game again. If macOS insists the app is damaged, run this once in Terminal from the folder with the app:

```
xattr -dr com.apple.quarantine Strandline.app
```

### Windows shows "Windows protected your PC"

The demo is not signed yet. Click **More info**, then **Run anyway**. When you first open the lobby, Windows may ask about network access — allow it if you want to play with friends.

### Where are my saves and the game log?

| System | Folder |
|---|---|
| macOS | `~/Library/Application Support/Godot/app_userdata/Strandline` |
| Windows | `%APPDATA%\Godot\app_userdata\Strandline` |
| Linux | `~/.local/share/godot/app_userdata/Strandline` |

Each pilot is a separate `pilot_<number>.json`. The log is `logs/godot.log` — please attach it to bug reports.

### Is there a pause?

In single player, yes: the <kbd>Esc</kbd> menu pauses the game. In a crew there is no pause — the world keeps running for everyone, so dock at a station before stepping away.

### Can I make it easier or harder?

Yes: **Easy**, **Normal** or **Hard** — in the lobby (the **Crew** panel) or in the <kbd>Esc</kbd> menu settings. It changes how many enemies you meet, how well they aim and how much jobs pay. In a crew the host's difficulty applies. See [Combat](../combat/#how-hard-is-it).

### What happens when my ship is destroyed?

The pilot ejects in a capsule and the ship is towed to the last station or spaceport you visited with its hull at 10%. What was in the hold is lost, except contract cargo. Your credits, installed gear and active contracts stay. A ship left behind in a collapsed pocket comes back the same way, at 10% hull: salvagers bring it in and send you a bill, the cargo is lost, the installed gear stays. In a story chapter, losing a ship sends you back to the last checkpoint.

### My guns stopped firing

Every gun turns only within its own arc. When you hold fire and a gun cannot reach the cursor, dots appear under the cursor (red — the gun hit its limit) or the text **outside gun arcs**. Turn the ship toward the target. A rail gun also needs energy to charge: a yellow ring with **low energy** means it is waiting for energy.

### I can't join my friend

Both of you need the same build. Over the internet, use [Tailscale](https://tailscale.com/download) or forward UDP port 24680 on the host's router — see [Playing with a crew](../crew/).

## Known issues in this demo

- No save during an on-foot fight (it restarts from the alarm).
- Co-op connects directly by address (Tailscale or an open port); there is no matchmaking yet.
- The Windows build is not signed.
- The Windows and Linux builds have not been tested on many machines yet — reports are very welcome.

Found something else? Post it in #bug-reports on our [Discord](https://discord.gg/wCaDuG5e4b) or open an issue on [GitHub](https://github.com/gigavat/Strandline/issues) — with what you did, what you expected and the log file.
