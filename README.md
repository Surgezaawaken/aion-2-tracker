<div align="center">
<h1>AION 2 Tracker</h1>
<p><strong>Single-player utility for aion 2 tracker</strong></p>
<p>Daily quests, weekly objectives, reset moments, boss windows and character milestones.</p>

<a href="https://surgezaawaken.github.io/aion-2-tracker/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://surgezaawaken.github.io/aion-2-tracker/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://surgezaawaken.github.io/aion-2-tracker/"><img src="assets/hero.svg" alt="AION 2 Tracker preview banner" width="920"></a>
</div>

## Purpose

AION 2 Tracker is a compact Windows companion aimed at **aion 2 tracker**. It reads and writes only your own files, targets single-player use, and leaves multiplayer traffic completely alone.

## Getting the build

The release lives at [https://surgezaawaken.github.io/aion-2-tracker/](https://surgezaawaken.github.io/aion-2-tracker/). Download, unzip, run. The same page is refreshed when 1.0.0 moves on.

Windows may ask for elevation once, when the app writes its settings folder for the first time. Decline and it still runs, it just cannot save.

## Inside the panel

| Feature | What it does |
|---|---|
| **Daily quest board** | The daily board lists every AION 2 quest you have picked up, grouped by region, with a tick column, a reward note and a counter that clears at each reset. |
| **Weekly objectives** | A separate weekly column holds the longer objectives, showing how many of seven days you have contributed and what remains before the week rolls over. |
| **Reset timers** | Countdowns to the next daily and weekly reset run on the rail, and you can set your own local offset so the numbers match the hour your server actually flips. |
| **World boss windows** | Each world boss gets a row with its spawn window, the channel you plan to join and a short note on the drop you are chasing, so you can plan an evening. |
| **Character milestones** | Milestone cards track level steps, gear goals and story chapters per character, with a done date so you can see which alt is lagging behind. |
| **Resource tallies** | Kinah, potions and crafting materials get simple running tallies against a target you type in, and the bar turns quiet grey once the number is met. |

## Design choices

The brief was short: cover one query well, keep the file count low, and explain every switch in plain words. Everything that did not fit that brief was left out.

- **Small surface.** One window, one build, no bundled extras.
- **Plain files.** Profiles are stored where you can back them up yourself.
- **Reversible.** Any change can be undone before the next launch.

## From archive to panel

1. **Add your characters.** Type each character name and level into the rail, then pick the ones you play this week. Every board, timer and milestone view filters to that selection.
2. **Fill the daily and weekly boards.** Tick quests as you finish them and the counter updates. Weekly rows keep their own tally, so a Tuesday evening shows exactly what is left before reset.
3. **Set the boss windows.** Give each world boss a spawn hour and the channel you plan to use. The rail sorts the list by time, so the next window sits at the top.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## Fair use

- This is a planning aid: it reads nothing from the game and changes nothing inside it.
- Reset hours and boss windows follow the schedule you enter; check them against your server after a patch.
- Keep notes about your own characters; do not paste account details or anything another player owns.
- One copy per player, for personal use. Do not resell the build or bundle it with paid services.
- Report a wrong boss hour or a broken reset count on the issue page so the schedule table can be corrected.

Single-player and offline only, and that is not a limitation of the build so much as the point of it. Server modes are simply not addressed.

## What you need

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A few hundred megabytes for the build and saved entries |
| Runtime | No separate runtime or subscription |

## Questions

<details>
<summary>Which AION 2 version does this work with?</summary>

The panel is not wired into the AION 2 binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will AION 2 online protection notice AION 2 Tracker?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits AION 2 files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to AION 2 Tracker itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Fine print

This is an independent utility with no approval from any publisher. Titles are named for compatibility only and remain trademarks of their owners. Back up your configuration before editing it.

<sub>Version 1.0.0 · 2026 · MIT License</sub>
