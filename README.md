# VerseOps

An unofficial desktop companion for Star Citizen, for Windows.

**Get it:** open the [latest release](https://github.com/TheViper115/VerseOps/releases/latest) and download `VerseOps_<version>_x64-setup.exe`. That one file is all you need.

**Unofficial fan-made tool. Not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries. Free, non-commercial.**

## What VerseOps is

- A small Windows app that runs beside Star Citizen.
- It counts down the Executive Hangar and the Ruin Station vault door, and alerts you before they open. The door's countdown starts from your mark: press **Door just opened** the moment it opens. A mark gives alerts for about two hours; after that, mark the door again.
- You can copy one of your own hangar timers, once synced, as a share code for a friend on the same server. Their VerseOps accepts the code until a day after that sync.
- It also runs countdowns and keeps track of your refinery jobs: enter the time the refinery terminal shows, and it alerts you when the job should be done.
- It shows community prices and prices you enter yourself, and plans where to sell a hold. It works out trade profit, and refining profit from the yield and fee you enter.
- It lets you try, save, share and compare ship loadouts. It shows the guns' damage and, where the data gives them, their shot speed, range and penetration distance; missile guidance (infrared, electromagnetic or cross-section); the ship's signatures; its cargo, counting fitted cargo modules; and its radar's figures, with an estimate of how far that radar may pick up a spaceship you choose, by a rule a CIG developer described in 2021, which VerseOps has not checked in the game. It also shows where a ship is sold or rented, by UEX's community reports.
- Its Item Finder shows the shops reported to sell an item, and lists items with no shop report as well, with what the game data says about getting them (crafting, loot, Wikelo exchanges). Where a game record is linked, an item's sheet shows its game facts and, when the record names one, its picture from the Star Citizen Wiki or Cornerstone; for some items it also shows where players report finding them, and for many more where Loot Verse, a fan site, places them by its reading of the game files (made into reports by VerseOps' script; the sheet says they were not checked one by one, and that the site's own page may show another game version). The Item Finder also shows where the game data says ores can spawn, and what Wikelo asks for and gives, with your own goals and notes of what you hold.
- Its Missions page lists the contracts the game data marks as released and gives a real title, with who gives them (where the data names a giver), the places the data lists for them, the pay the data names, the reputation the data names for each contract and each of its variants, and the blueprints they can give. It can sort them by their largest reputation gain, and **Reputation with** lists only the contracts whose data names a reputation gain with the faction you pick.
- If version 1.5.0 or 1.6.0 of VerseOps put MrKraken's StarStrings (a community language pack in which many contract titles and descriptions show reputation figures) into your game, **Settings > Language pack** takes it out again when you press **Remove**. VerseOps no longer installs or updates it: the terms Cloud Imperium Games sets for the game's live data tell a tool not to change game files, and whether that covers a language file a player asks for is not clear.
- It can show the hangar, the vault door and your running countdowns in a small overlay on top of the game, when the game runs in borderless windowed mode. With **Settings > Event feed > Show game events in the overlay** switched on (after choosing the game's `Game.log` there), the overlay also shows your own HUD notifications, read from that log file; the lines are not saved or sent anywhere.
- With the game's own live data it can show your ship, your jump, the contract you track and how the server runs while you play, on a page of its own and on the overlay, and on that page also how your balance changed and where you are. It can tell you when something needs you: a door open at takeoff, fuel running low, a long jump about to end. This is off until you switch it on, and what the game says stays on your PC: see [Live game data](#live-game-data).
- It shows what RSI's own status page says about the game's servers, and can tell you when they are back after a maintenance.
- In **Settings > Back up and restore** it can save your timers and refinery jobs, loadouts, own prices, the hold in My Haul, calculator inputs, Wikelo notes and goals, most of your settings and the game numbers to one file in a `VerseOps backups` folder in your Documents, and restore them from it.
- You can choose its accent colour from 25 in **Settings > Appearance > Accent colour**. Red, amber and green are not among them: VerseOps uses those to mark danger, warnings and things that are fine.

The hangar's built-in timer and the vault door run on community-measured figures, so their times are "about". Once VerseOps learns of a game patch (its sources can be hours behind the game), the built-in hangar timer, **Community default**, reads **Old clock** and gives no alerts until a VerseOps with the community's clock for that patch comes; for Star Citizen 5.0.0 none had been posted when VerseOps 1.7.0 was made. A newer VerseOps keeps a game numbers file you edited: **Reset to defaults** in **Settings > Game numbers** then takes its numbers in place of your changes. VerseOps does not pause a hangar timer of your own: one synced before a patch is very likely wrong. Sync it again from the hangar's lamps once you have seen one of them change (when they work, that takes at most 24 minutes): on 22 December 2026 the maker of the community's tracker reported that they have stood still since 5.0 (Issue Council STARC-227744), and a timer synced from lamps that stand still is wrong. UEX's prices, and where players report finding items, are community reports; the places taken from Loot Verse are a fan site's reading of the game files. Ship, item and mission facts come from the game data as the Star Citizen Wiki API serves it, and some ship figures are estimates; until that ship data is loaded, My Haul and the trade margin take a ship's cargo from UEX and say so. The server status is only what RSI's status page says. Nothing in it is exact, and the app itself is unofficial.

## Live game data

Since version 5.0.0 Star Citizen itself can tell programs on your PC what is going on; its options call this **Game Telemetry**. VerseOps can listen to that. It is off until you switch it on in two places: in VerseOps (**Settings > Live game data**, which shows the steps) and in the game's own options.

**What it does**

- It shows the ship you are in (shields, health, fuel, boost, speed, height, flight mode, landing gear, doors, guns, how many decoys and how much noise are left, warning lights), your jump and how far your fuel may still take you (learnt from your own jumps), the contract you track with the reputation and blueprints your saved mission data names for it, how your balance changed in this session, your health, oxygen, food, drink and CrimeStat, where you are, whose law holds there and which server it is, and your frame rate, ping and lost packets beside the server's frame rate. All of it is on the **Live** page; the overlay has rows for the ship (or you on foot), the jump, the contract and the frame rates. **Settings > Overlay > Layout** draws them in one block, or puts what needs a quick look (shields, health, fuel, warnings) in parts round your screen: beside the dashboard, beside the picture the game draws of the ship, or round the crosshair. You can move every part, for every ship or for one kind of ship.
- It warns you of doors open at takeoff, low fuel or oxygen, a change of your CrimeStat, a long jump about to end or ending early, and, once you switch that one on, low shields. You choose which, and at what limit.
- Ships, My Haul and Trade margin offer the ship you are in. Ships also compares the guns the game names with your loadouts. Prices, the Item Finder and Missions put what is near you first. A timer you set while the game named your server tells you later when you are on another server.

**What it cannot do**

- It only listens. VerseOps presses no key in the game, changes nothing there and never acts for you.
- The game does not say who is near you, who shot whom, how many players are on your server, what is in your hold or how much ammunition is left. (The game itself can show the number of players, on its own screen: type `r_displayinfo 1` in its console.) Players report that it says nothing about some ground vehicles either, such as the Ursa and the Ballista. A figure the game leaves out reads **Not known** (a dash on the overlay) or is not drawn, instead of 0, wherever VerseOps can tell the two apart.
- The game tells VerseOps about a ship only while you sit in it, and nothing once you stand up. It says the most to the pilot: from a turret, players report, some figures are missing (hydrogen, decoys, noise), and in a turret or a crew seat VerseOps gives no warnings about the ship. The alarm before a long jump ends is the exception: VerseOps counts the jump on from the game's last figures, so it also comes while you walk through the ship. But VerseOps cannot tell you that a jump ended early once you have left your seat.
- For the frame rates, your ping and lost packets, and the server you are on, the game needs a second option switched on as well: **Game Telemetry Debug Info**, beside **Game Telemetry**.
- The game sends your balance, not what a change was for, so VerseOps does not say what you were paid for or what you sold.
- A game patch can change what the game sends. Live game data may then show less, or nothing, until a newer VerseOps comes.

**How it uses the data**

- VerseOps uses it only to show you the things above and to warn you. It connects to the game on this PC alone (`127.0.0.1`), and by itself it puts nothing the game says into a web request, a backup, a share code or a log. Nobody else gets it, the maker of VerseOps included.
- When you open the ship you are in or the contract you track, VerseOps may ask the Star Citizen Wiki API for its game data, as it does when you search for it yourself. What that answers is saved on your PC, with the time you opened it, as for any ship or contract you open; **Settings > Ship data** and **Settings > Missions** delete that. A ship you take into Ships, My Haul or Trade margin is saved there as if you had picked it yourself, and a ship you move the overlay's parts for is saved with their places in your settings. A backup holds both, and **Delete saved live data** leaves them: **Put them back** in **Settings > Overlay > Layout** takes out the places of the ship picked under **Places for**, in the layout shown (each layout has its own); in My Haul and Trade margin choose another ship or none; Ships keeps the last eight ships you opened (**Recently opened**); no button empties that list, but a ship drops out once you have opened eight others after it.
- For the connection it reads the passphrase the game keeps for this in its own folder (when several people play from that folder, each one's, tried one after the other), and only reads it. If you paste the passphrase yourself, VerseOps keeps it encrypted for your Windows account until you press **Forget it**: **Delete saved live data** does not touch it, and it stays after you uninstall VerseOps unless you tick "Delete the application data" (which deletes it only for the Windows account that runs the uninstaller, so press **Forget it** first when you uninstall with another account's password).
- It keeps three things, in one plain file on your PC (`live.json` in `%APPDATA%\app.verseops.desktop`, not encrypted):
  - your balance in this session (at its start and now), each change of it with its time and place, and how long you played;
  - your last jumps in each kind of ship, with when they ended, how far they went and the quantum fuel they took;
  - which server you set a timer on.
- They stay until you press **Settings > Live game data > Delete saved live data**, also after you uninstall VerseOps. The uninstaller's box "Delete the application data" deletes them only for the Windows account that runs the uninstaller, so press the button first when you uninstall with another account's password. While **Use live game data** is on, VerseOps begins to keep them again as you play (your balance within half a minute, your jumps with the next longer one, a timer's server when you next set that timer): switch it off first if you want nothing kept. A new session, after a break of more than three hours or when you press **Start again**, takes the place of the one before.
- Everything else is shown and forgotten, except what is named above: a ship or a contract you open, and a ship you take into Ships, My Haul or Trade margin or move the overlay's parts for. When VerseOps shows a Windows notification, Windows gets its words and can keep them in its own list until you clear it. For warnings these notifications are off until you switch them on. A timer's alert can bring one too, and its words can name the server you set the timer on. Your player name, which the game sends too, is not read at all.
- Once it is on, VerseOps listens whenever the game runs, also while its window is closed and it sits in the tray. To stop it, switch off **Use live game data** in VerseOps, or **Game Telemetry** in the game.

VerseOps is an independent fan project. Cloud Imperium Games and Roberts Space Industries neither endorse nor support it.

**Need help, or have a question about your data?** [Write a private report on GitHub](https://github.com/TheViper115/VerseOps/security/advisories/new). GitHub shows it only to you and the maker of VerseOps. GitHub calls the form **Report a vulnerability**, because it is made for security problems, and it needs a GitHub account. Leave out passwords and the game's passphrase.

## Install

VerseOps is for Windows 10 or 11 (64-bit).

1. Download `VerseOps_<version>_x64-setup.exe` from the [latest release](https://github.com/TheViper115/VerseOps/releases/latest) and run it.
2. The installer is not signed with a certificate, so Windows SmartScreen may warn about the file. If a blue window says "Windows protected your PC", choose **More info** and then **Run anyway**.
3. Windows asks whether the installer may make changes to this PC, and names an unknown publisher. Say yes.
4. Follow the installer. Keep the folder it suggests, `C:\Program Files\VerseOps`.

Why the installer needs administrator rights: VerseOps can be restarted as administrator so that its shortcuts work while the game is in front. A program that may run as administrator must lie where a program with normal rights cannot replace it, and `C:\Program Files` is such a place. VerseOps itself runs with normal rights unless you ask for more.

VerseOps draws its window with Microsoft's WebView2, which Windows 11 has. On a PC without it, the installer fetches it from Microsoft.

Closing or minimising the window sends VerseOps to the tray, so that timers and alerts go on. **Quit** is in the tray icon's menu.

## Updates

From version 1.2.0 on, VerseOps looks for a newer version by itself: about half a minute after it starts and then every 6 hours, also from the tray. When there is one it says "VerseOps X is available" (X is the new version).

- Nothing is downloaded or installed until you press **Update now**. Windows then asks for permission, as it did for the first install, and VerseOps comes back by itself as the new version. Your timers, settings and loadouts are kept.
- **Later** puts the notice away for that version. **Settings > Updates** keeps offering it, and has **Check now**.
- What is asked: two small files of the latest release on this page, `latest.json` and `latest.json.sig`, over https from `github.com`. They hold the newest version number, a few words about it, and a signature. Nothing about you or your game is sent. As with any web request, GitHub sees your internet address.
- The download is the same setup file you see on the release page. VerseOps checks the list and the setup file against a key that is built into the app, and refuses anything that was not made with VerseOps' own key.
- To switch the check off: **Settings > Updates > Check for updates**. VerseOps then asks GitHub nothing by itself.

Version 1.1.0 and older do not update themselves: install 1.2.0 or newer by hand once, over the old one. Your data is kept (it lies in another folder). If the installer offers to uninstall the old version first and you let it, leave the uninstaller's box "Delete the application data" unticked.

## What this page holds

Only the released files, this text and the form for private reports. Beside each setup file lie three small files for the app's updater (`.sig` files and `latest.json`); you do not need them.

## Your data and privacy, in short

**Need help, or have a question about your data?** [Write a private report on GitHub](https://github.com/TheViper115/VerseOps/security/advisories/new): GitHub shows it only to you and the maker of VerseOps. It needs a GitHub account.

VerseOps has no account and reports nothing about you, or what you do, to anybody. (The game's own option **Game Telemetry** is another thing: with it the game tells programs on your PC what is going on. VerseOps can listen to it, and what it hears stays on your PC: see [Live game data](#live-game-data).) It asks seven services, at the addresses it comes with:

| Service | For what |
| --- | --- |
| UEX (`api.uexcorp.uk`, with `api.uexcorp.space` as a second address) | Prices, terminals, the live game version |
| Star Citizen Wiki API (`api.star-citizen.wiki`) | Ships and parts; the game facts of an item when you open its sheet in the Item Finder; the Item Finder's game records, ore places and Wikelo exchanges; the mission list, each variant's reputation and a contract's details on the Missions page |
| RSI status page (`status.robertsspaceindustries.com`) | What RSI says about the game's services |
| Star Citizen Wiki pages (`starcitizen.tools`) | The community note of an item whose sheet you open in the Item Finder |
| Star Citizen Wiki pictures (`media.starcitizen.tools` and `cdn.star-citizen.wiki`) | The picture of an item whose sheet you open in the Item Finder |
| Cornerstone pictures (`cstone.space`) | The same, when the item's game record names a picture on Cornerstone's site instead. Of Cornerstone VerseOps takes the pictures alone. |
| GitHub (`github.com`, this page, and its file servers whose names end in `githubusercontent.com`) | Whether a newer VerseOps exists, and the setup file when you press to update |

- They are plain requests for public data, over https. No account, no key, and nothing about you is sent. A request names the thing whose data it asks for, such as a ship or a contract you open: also the ship you are in or the contract you track, but only when you open it (see [Live game data](#live-game-data)). As with any web request, the service sees your internet address. The requests say that they come from VerseOps, with its version number and the address of this page.
- These are the addresses as shipped. The first four are in VerseOps' game numbers file (`game-config.json`, under `uex`, `shipData`, `serverStatus` and `itemFinder`), which you can edit; if you change one there, VerseOps asks that address instead. The picture hosts and GitHub are built into the app.
- When UEX or the Star Citizen Wiki API answers a request by pointing it to another address, VerseOps follows it, as a browser would: at most five times, over https only, and never to this PC or a local network. RSI's status page, the wiki's pages and the picture hosts are never followed to another host, and GitHub only to its own file servers.
- That is what VerseOps itself asks. If Windows is set to use a proxy, these requests go through it. WebView2, the part of Windows that draws the window, is Microsoft's, and VerseOps does not control it.
- These can be switched off in the app's Settings: the server status (**Server status > Check RSI's server status**: then RSI's status page is not asked at all), the check for updates (**Updates > Check for updates**: then VerseOps asks GitHub nothing by itself; **Check now** still asks once), item pictures (**Item Finder > Show item pictures**: then no picture is asked for) and community notes (**Item Finder > Show community notes from the Star Citizen Wiki**: then the wiki's pages are not asked).
- Apart from the live data the game itself hands out (above), VerseOps does not read the game's memory or its network traffic, and it sends the game no input. It changes the game's folder only when you press **Remove** in **Settings > Language pack**, and only in the LIVE folder of the game you chose in **Settings > Live game data** or **Settings > Event feed**:
  - **Remove** deletes the `global.ini` an earlier VerseOps wrote under `LIVE\data\Localization\english\`, and takes the line VerseOps added out of `LIVE\user.cfg`, as long as they are still as VerseOps wrote them (it puts your old language line back where VerseOps changed one, and deletes a `user.cfg` that VerseOps made and that holds nothing else). It puts back the `global.ini` that was there before VerseOps' first install when VerseOps still holds it as it was set aside. It leaves the folders `data\Localization\english` in place, also when VerseOps made them.
  - Remove changes nothing while `user.cfg` has more than one `g_language` line, or while a `global.ini` other than the one from before VerseOps' first install has replaced the one VerseOps wrote: leave one such line, or delete that file by hand, then press **Remove**.
  - VerseOps does this with your own Windows rights, also when it runs as administrator: then it borrows the rights of your Windows desktop for these files, and changes nothing when it cannot. On an administrator account with Windows' account control (UAC) switched off, every program runs as administrator, the desktop included, so VerseOps cannot take the pack out there: delete that `global.ini` by hand.
  - Until you press **Remove**, a pack VerseOps installed stays in the game, also after you uninstall VerseOps, and it lacks the texts each new game patch adds.
  - Press **Remove** before you uninstall: with the uninstaller's box "Delete the application data" ticked, the uninstaller deletes, for the Windows account that runs it, the `global.ini` files VerseOps set aside and VerseOps' note of what it wrote and changed in the game folder, so a VerseOps installed again can no longer take the pack or its `user.cfg` line out. Remove puts back only the `global.ini` from before VerseOps' first install: one that a later **Update** set aside stays in VerseOps' folder after Remove, and the uninstaller deletes it too when that box is ticked.
  - When that note is gone already, or the game folder was moved since the install, the panel offers no **Remove**: delete `Data\Localization\english\global.ini` in the LIVE folder by hand, and put your own `g_language` line back into `user.cfg` if you had another language there.

## Credits and thanks

VerseOps shows other people's work. Thank you to:

- **Prices:** [UEX](https://uexcorp.space) (uexcorp.space). Community reports: latest and ~15-day average.
- **Ship, item and mission data:** [Star Citizen Wiki API (api.star-citizen.wiki)](https://api.star-citizen.wiki). The data is for non-commercial use only.
- **Ship figures:** worked out with the rules of [ScDataDumper](https://github.com/octfx/ScDataDumper), the open data generator behind the Star Citizen Wiki API. Some of them are estimates, and the Ships page says which.
- **Hangar community timer reference:** [exec.xyxyll.com](https://exec.xyxyll.com) by Xyxyll (MIT licence).
- **Server status:** [RSI status page (status.robertsspaceindustries.com)](https://status.robertsspaceindustries.com). The status words and the notices VerseOps shows from it are RSI's own.
- **Item pictures:** Star Citizen Wiki ([starcitizen.tools](https://starcitizen.tools) and [star-citizen.wiki](https://star-citizen.wiki)) and Cornerstone ([cstone.space](https://cstone.space)), credited under each picture. The items shown are game content of Cloud Imperium Games.
- **Community notes:** Star Citizen Wiki ([starcitizen.tools](https://starcitizen.tools)), text under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), quoted as its editors wrote it with the page and its edit date under each quote.
- **Where players find it:** reports gathered by VerseOps; those researched from players and guides were checked one by one, and each source is linked under its report.
- **Loot places:** [Loot Verse (loot-verse.com)](https://loot-verse.com), a fan site that reads them from the game files; each report taken from it links to the site.
- **Live game data:** what the running game sends is read by the message definitions of the Star Citizen SDK ([github.com/cig-oss/starcitizen-sdk](https://github.com/cig-oss/starcitizen-sdk)), copyright Cloud Imperium Games. The reader itself is VerseOps' own. The SDK's terms are in the app: **Settings > About and credits > Show the SDK's terms**.
- **Language pack:** StarStrings by MrKraken ([github.com/MrKraken/StarStrings](https://github.com/MrKraken/StarStrings)), which versions 1.5.0 and 1.6.0 of VerseOps downloaded from his own GitHub release on a press and copied without changes. This version only takes it out again. VerseOps does not host, change or bundle it.

Fonts, each under the SIL Open Font License 1.1: Rajdhani, Inter, JetBrains Mono (from the Fontsource packages).

Libraries, with the licences their packages state:

| Library | Licence |
| --- | --- |
| Tauri, with its store, notification, global shortcut, single instance and opener plugins | Apache-2.0 OR MIT |
| React, React DOM, React Router | MIT |
| Motion | MIT |
| zustand | MIT |
| uFuzzy (`@leeoniya/ufuzzy`) | MIT |
| clsx | MIT |
| Lucide (`lucide-react`) | ISC |
| Tailwind CSS | MIT |
| Vite, Vitest, jsdom, Testing Library | MIT |
| TypeScript | Apache-2.0 |
| rodio, reqwest, url, serde, serde_json, base64, windows, flate2, sha2, http (Rust crates) | MIT OR Apache-2.0 |
| h2, tokio, bytes (Rust crates; they carry the connection to the game) | MIT |
| prost (Rust crate; it reads the game's messages) | Apache-2.0 |
| minisign-verify (Rust crate; it checks the signature of an update) | MIT |

VerseOps contains no RSI or CIG logos, and its look is its own. The one place that shows game art is the Item Finder's item sheet: the picture of an item, from the Star Citizen Wiki or Cornerstone, with its source under it.
