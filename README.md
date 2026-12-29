# TLB Launcher

The desktop launcher for **The Lost Battalion**, an Arma 3 milsim unit. Sign in with your TLB account, keep the unit's modpacks in sync, and join a TLB server with one click.

**[Download the latest installer](https://github.com/TLB-MilSim/TLB-Launcher-Releases/releases/latest)** (`TLB.Launcher_<version>_x64-setup.exe`, Windows 10/11, 64-bit)

![The Modpacks page: active and archived modpacks, and the selected pack's version, size and mods](images/launcher-modpacks.png)

## Getting started

1. Download and run the installer. Windows may warn about an unknown publisher, because the launcher isn't code-signed. Click **More info** → **Run anyway**.
2. Click **Sign in with TLB** and sign in in your browser. You need a TLB account and the Member role in the unit Discord.
3. The launcher finds your Arma 3 folder by itself. You can change it in **Settings**.
4. Open **Modpacks**, pick the modpack for the server you play on and let it subscribe to the missing mods. Steam downloads them.
5. On the **Dashboard**, click **Join** next to a server.

Steam has to be running. The launcher updates itself; you don't need to download new versions by hand.

## What it does

- **Servers.** The TLB servers with live status, map, mission and players. **Join** starts Arma 3 straight into the server, with the server's modpack. Password-protected servers ask for the password once per session. Your Steam Play button and Arma 3 Launcher settings are left alone, and BattlEye is not used.
- **Modpacks.** One modpack per server. The launcher checks your Steam Workshop folder against it and subscribes to everything missing in one go. It shows the version, download size, base mods and optional mods, with the recommended ones ticked. Each modpack is also added to the Arma 3 Launcher as a preset, and can be exported as an `.html` preset. **Play with this modpack** starts Arma 3 with your selected mods without joining a server.
- **Mod clean-up.** Finds Workshop mods that no TLB modpack uses anymore, from archived packs or taken out of a pack in an older version, and shows how much space they take. When there's 1 GB or more to free, a popup and a banner on the Modpacks page tell you. You pick which ones to remove (**Clean up mods** on the Modpacks page), and the launcher unsubscribes them through Steam. Mods you subscribed to yourself, mods in your own presets and mods you mark **Keep** are never ticked.
- **News and events.** Unit news, the message of the day, and upcoming operations and trainings with RSVP.
- **Profile.** Your unit record, attendance history and qualification badges.
- **Discord.** Shows TLB on your Discord profile, with **Join TLB** and **Website** buttons. In **Settings** you pick what it shows: the unit, your rank and role, your squad, your service record, the next operation, or several in turn. Hovering over your rank badge on Discord shows your rank and when you were promoted.
- **Steam library artwork.** Optional (**Settings** → *Replace Steam library artwork*): Arma 3 gets the TLB cover, background, logo and wide cover in your Steam library. Restart Steam to see changes.
- **Settings.** Launch parameters, download bandwidth limit, ACRE2 / TeamSpeak plugin, a mod health check, and the update channel.

<table>
<tr>
<td width="62%"><img src="images/steam-game-page.jpg" alt="Arma 3 in the Steam library with the TLB background and logo"></td>
<td><img src="images/discord-presence.png" alt="Discord profile showing Playing The Lost Battalion with Join TLB and Website buttons"></td>
</tr>
<tr>
<td colspan="2"><img src="images/steam-library-home.jpg" alt="Steam library with the TLB wide cover under Recent games and the TLB cover under All games"></td>
</tr>
</table>

*Top left and bottom: an illustration of Steam's library with TLB artwork switched on. Top right: TLB on a Discord profile.*

<table>
<tr>
<td width="50%"><img src="images/mod-cleanup-list.png" alt="Clean up unused mods: 25 mods (30.04 GB) no longer used by TLB, each with the archived modpack it came from, its size, and Workshop and Keep links"></td>
<td><img src="images/mod-cleanup-groups.png" alt="Clean up unused mods with the groups folded: No longer used by TLB, Not from TLB, and In use"></td>
</tr>
</table>

*Mod clean-up. Left: the mods no TLB modpack uses anymore, each with the pack it was last in. Right: the same list folded into its three groups; only the first is ticked to remove.*

## Updates

| Channel | Gets | Set in |
|---|---|---|
| **Stable** (default) | Public releases, e.g. `0.7.0` | Settings → Update channel |
| **Testing** | Also dev builds (prereleases), e.g. `0.7.4` | Settings → Update channel |

Every update is signed, and the launcher checks the signature before installing.

## Uninstalling

Windows **Settings → Apps → Installed apps → TLB Launcher → Uninstall**. If you leave the unit, the launcher offers to uninstall itself.

---

This repository holds only the release builds and the update feed; the source code is private. For help, ask in the TLB Discord.
