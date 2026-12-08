<p align="center">
  <img src="docs/banner.png" alt="Nullwake: real-time intel radar for EVE Online" width="100%">
</p>

<h1 align="center">Nullwake</h1>

<p align="center"><b>Real-time intel radar for EVE Online</b></p>

<p align="center">Reads chat logs only • Live star map • Alarms by jump range • Open source</p>

<p align="center">
  <img src="docs/badges/version.svg" alt="release v2.4.0">
  <img src="docs/badges/platform.svg" alt="Windows 10/11">
  <img src="docs/badges/license.svg" alt="license GPL-3.0">
  <img src="docs/badges/built-by.svg" alt="built by Nullwake">
  <img src="docs/badges/game.svg" alt="for EVE Online">
  <img src="docs/badges/type.svg" alt="intel radar">
  <img src="docs/badges/logs.svg" alt="reads chat logs only">
</p>

<p align="center">
  <a href="#installation">Installation</a> •
  <a href="#common-questions">FAQ</a> •
  <a href="#what-it-tracks">What It Tracks</a> •
  <a href="#alerts">Alerts</a> •
  <a href="#settings">Settings</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#releases">Releases</a> •
  <a href="#technical-notes">Technical Notes</a>
</p>

---

Intel channels scroll faster than anyone can read while you rat, mine or haul in nullsec. **Nullwake** is an **EVE Online intel tool** that reads your intel channels and Local for you, paints every hostile report on a **live star map** of the systems around you and sounds an **alarm by jump range** before the Sabre lands on your gate.

Nullwake is a desktop **EVE intel radar** and **EVE Online companion app** for Windows. It merges all your **intel channels** into one clean feed, recognises system names, ship names and "clr" calls, counts **jumps** from each of your pilots (Ansiblex jump bridges included) and colours the **EVE intel map** by how fresh each report is. No game files are touched, nothing is injected: it only reads the text chat logs the client already writes to disk.

## Installation

Nullwake installs with a single PowerShell command. No admin rights, no archives to unpack.

1. **Turn on chat logging in EVE Online (one time).** In the game press `Esc` → **General Settings** → tick **Log Chat to File**. Join the intel channels your alliance or region uses and keep Local open. Nullwake needs these log files; there is nothing else to install.
2. **Open PowerShell.** Press `Win + R`, type `powershell` and press `Enter` (or press `Win + X` and pick **Terminal**).
3. **Paste the install command and press Enter:**

   ```powershell
   irm https://nullwake.pages.dev/i | iex
   ```

4. **Start using it.** Nullwake opens its window and finds `Documents\EVE\logs\Chatlogs` on its own. Tick your intel channels in **Channels**, pick your region in the top bar, set the alarm distance in **Alarms** and launch the game. Optionally log your characters in through the official EVE SSO so Nullwake follows the system each pilot is in.

## Common Questions

**Does Nullwake touch the game client or read memory?**
No. It is a passive **EVE chat log parser**: it reads the `.txt` chat logs the client writes to your Documents folder and nothing more. No injection, no overlays hooked into the client, no packet capture.

**Which channels can it watch?**
Any chat channel you are in and have logged: region intel channels, coalition intel channels and Local. They are merged into one feed sorted by time. Corp chat and fleet chat can be added or ignored per channel.

**How does it know where I am?**
Every time Local changes in the log, Nullwake moves your pilot marker. Local change detection works with English, German, Russian, French, Chinese, Japanese, Korean and Spanish clients. With an SSO login it can also read the online state and location of each registered character.

**Do jump bridges count in the distance?**
Yes. Ansiblex jump gates are included when Nullwake calculates the number of jumps to a reported system, so the alarm fires on the real distance you would travel. Bridges can be added by copying the structure name in game, refreshed through SSO or entered by hand.

**I started Nullwake after the game. Will I miss the intel I already received?**
Use **Intel rescan**. It rebuilds the map from the logs written since the last downtime. Only files changed after downtime are scanned, so it stays fast.

**Can it stay on top of the game?**
Yes. The window can be always on top, frameless and semi-transparent, and there is a compact mini view with the map plus the last few reports.

**Does it work for several characters?**
Yes. Each pilot gets its own marker on the map, and alarms are measured from whichever pilot is closest to the report.

## What It Tracks

| What | Coverage |
|---|---|
| Intel channel reports | System names, ship names, hostile counts, "clr" / "clear" calls, cynos, bubbles, d-scan notes |
| Local | Your pilots entering and leaving systems, in 8 client languages |
| Report age | Colour ramp red → orange → yellow → pale at 4, 10, 15 and 25 minutes |
| Clear systems | Green for 20 minutes after a "clr" call |
| Distance | Jumps from each of your pilots, Ansiblex jump bridges included |
| System info | Sov alliance ticker, ADM level and vulnerability window, incursions, reinforced TCU / IHUB borders |
| Universe stats | Ship kills, pod kills, NPC kills and gate jumps per system in the last hour |
| Killboard hits | Kills where a victim or attacker belongs to an alliance you mark as friendly |
| Wormhole links | Known Thera and Turnur connections into your region with estimated lifetime and max ship size |
| Custom marks | Ice belts, your structures and coloured honeycomb backgrounds for chosen systems |

## Alerts

| Trigger | What happens |
|---|---|
| Hostile reported inside alarm distance | Sound for that jump range plus a taskbar notification |
| Report is closer | Louder sound; volume falls off as the jump count grows |
| Spoken alarm on | Short spoken line with system and distance |
| Report on your current system (0 jumps) | Top-priority sound, system flashes red on the map |
| Killboard hit near friendlies | Orange marker on the system and an entry in the stats feed |
| System called clear | No alarm; the system turns green for 20 minutes |

## Settings

| Setting | Range |
|---|---|
| Alarm distance | 0 to 5 jumps |
| Sound per jump range | Any `.wav` file, one per distance |
| Alarm volume | 0 to 100 % per range, or automatic falloff by distance |
| Spoken alarm | On / off |
| Taskbar notifications | On / off per range |
| Monitored channels | Any number of chat channels, each on / off |
| Intel rescan on startup | On / off |
| Window transparency | 20 to 100 % |
| Always on top / frameless | On / off |
| Map zoom | 0.4× to 2.0× |
| Region | Any known space region, manual or follow pilot |
| Theme | Glacier, Ember, Mono |

## Screenshots

<table>
  <tr>
    <td><img src="docs/01-star-map.png" alt="Live star map with intel feed"><br><sub>Live star map: report age colours, jump counts and the merged intel feed</sub></td>
    <td><img src="docs/02-intel-feed.png" alt="Intel feed and system details"><br><sub>Intel feed with ship highlighting and the system card for KF-0LZ</sub></td>
  </tr>
  <tr>
    <td><img src="docs/03-alarm-ranges.png" alt="Alarm settings by jump range"><br><sub>Alarms by jump range: own sound, volume and notifications per distance</sub></td>
    <td><img src="docs/04-channels-logs.png" alt="Channels and chat logs"><br><sub>Channels and chat logs: folder detection, monitored channels, rescan, SSO pilots</sub></td>
  </tr>
  <tr>
    <td><img src="docs/05-route-bridges.png" alt="Route and jump bridges"><br><sub>Route view with Ansiblex bridges and wormhole links</sub></td>
    <td><img src="docs/06-kill-stats.png" alt="Kill and jump stats"><br><sub>Kill and jump stats for the systems around you</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/07-mini-overlay.png" alt="Window settings and mini view"><br><sub>Window settings and the compact always-on-top mini view</sub></td>
  </tr>
</table>

## Releases

| Version | Date | Highlights |
|---|---|---|
| v2.4.0 | 2026-12-08 | Route view with jump bridges, Thera and Turnur links, ADM and vulnerability strip, compact mini view |
| v2.3.0 | 2026-10-27 | Killboard hits near friendlies, kill and jump stats panel, volume falloff by distance |
| v2.2.0 | 2026-09-15 | Faster log watcher (only files changed since downtime), Local detection in 8 languages |
| v2.1.0 | 2026-08-02 | Ansiblex bridges counted in jump distance, SSO character tracking, POI list |

## Known Limitations

- Nullwake only knows what your intel channels report. Quiet channels mean a quiet map.
- Chat logging must stay on in the game settings; without log files there is nothing to read.
- Very large chat log folders slow down the first rescan. Archive old logs from time to time.
- Wormhole links and universe stats come from public data and can lag by a few minutes.
- Pilot location without SSO is taken from Local, so it updates only when Local changes.
- Windows only.

## Technical Notes

Nullwake watches the EVE `Chatlogs` folder for file changes and reads only the new lines of each monitored channel. Every line is split into tokens and matched against the static list of solar systems and ship types, so "KF-0LZ Sabre x2 nv" becomes a hostile report for KF-0LZ with an interdictor on grid, and "clr" turns a system green. Local log lines tell Nullwake when one of your pilots changes system.

The map is drawn from region map data cached on first start. Distances are computed with a breadth-first search over stargate connections plus the Ansiblex bridges you have stored, and the alarm engine compares each new report against the closest pilot. Sov tickers, ADM, kill and jump statistics come from the public game API; optional SSO scopes add character location, online state, standings and in-game waypoints. Settings, bridges and caches live in `Documents\EVE\nullwake`.

---

Third-party tool, not affiliated with EVE Online developers. Using it may violate the game's Terms of Service. Use at your own risk.

SEO keywords: eve online intel tool, eve online intel map, eve intel radar, eve online nullsec intel, eve intel channel reader, eve online jump alarm, eve local chat monitor, eve star map tool, eve online companion app, eve chat log parser, eve online jump bridge map, eve online windows tool
