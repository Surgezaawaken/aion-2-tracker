<div align="center">
<h1>AION 2 Tracker</h1>
<p><strong>Single-player utility for aion 2 tracker</strong></p>
<p>Daily quests, weekly objectives, reset moments, boss windows and character milestones.</p>

<a href="https://surgezaawaken.github.io/aion-2-tracker/#download"><img src="https://img.shields.io/badge/get-the%20build-3f5f7a?style=flat-square" alt="Get the build"></a>
<a href="https://surgezaawaken.github.io/aion-2-tracker/"><img src="https://img.shields.io/badge/landing-page-3f5f7a?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-3f5f7a?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-3f5f7a?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://surgezaawaken.github.io/aion-2-tracker/"><img src="assets/hero.svg" alt="AION 2 Tracker panel preview" width="920"></a>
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
<summary>Does the aion 2 tracker connect to the game?</summary>

No. You type quests, characters and boss hours yourself, and the tool keeps the counts, the reset countdowns and the milestone dates. Nothing is read from the client or sent anywhere.
</details>
<details>
<summary>How are reset timers calculated?</summary>

You enter the daily and weekly reset hour your server uses, plus a local offset if you play on a different region. The rail counts down to the next flip and rolls the boards over when it passes.
</details>
<details>
<summary>Can I track more than one character?</summary>

Yes. Add each character separately and mark the ones you are actively playing. Milestones, resource tallies and quest ticks stay attached to the character you selected on the rail. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>What happens to a quest when the reset passes?</summary>

Daily rows clear their ticks and keep a short history line, so you can see how many days in a row you finished the board. Weekly rows hold until their own reset arrives.
</details>
<details>
<summary>How do world boss windows work?</summary>

Each boss row stores a spawn hour, a channel and a note. The rail sorts rows by the next time they come up, and a window stays visible after it opens until you dismiss it.
</details>
<details>
<summary>Does it work without an internet connection?</summary>

Everything you enter is stored on the machine you use, so boards, timers and tallies keep working without a connection. Boss hours and reset hours are whatever you last typed in.
</details>

## Fine print

This is an independent utility with no approval from any publisher. Titles are named for compatibility only and remain trademarks of their owners. Back up your configuration before editing it.

<sub>Version 1.0.0 · 2026 · MIT License</sub>
