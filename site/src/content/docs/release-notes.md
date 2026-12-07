---
title: Release notes
description: What changed in each version of Abstractica.
---

What's new and fixed in each version, newest first. Abstractica
[updates itself](/getting-started/install/#updates); every installer is on the
[releases page](https://github.com/elsewares/abstractica-releases/releases).

## v1.0.0-beta.2

*Released 30 November 2026* · [Download](https://github.com/elsewares/abstractica-releases/releases/tag/v1.0.0-beta.2)

The second build of 1.0, aimed at people who have never played Ironsworn or Starforged.

### A guided tutorial for new players

The first time you open Abstractica with no campaigns, the campaign list offers to walk you
through your first one: choosing a game, setting it up, writing an opening, and making your first
move. It takes about fifteen minutes. A small card beside the screen points at what to use next
and explains it. When you ask, it can open the right panel or dialog, or drop in a suggested
opening, but it never rolls, chooses, or creates anything for you. Stop at any point and pick it
up where you left off, even after quitting; **I know the game — skip** puts it away. Replay it
from **Settings → Tutorials** or from **Help**. It begins by making a new campaign, so the free
version, which has room for one, can start it only while it has none.

### Ironsworn's setting truths

Ironsworn has the eleven truths from the rulebook, each with its three options and a roll if you
would rather let the dice decide. A new Ironsworn saga begins with a **Settle your truths** step,
which you can put off until later. Sagas already under way gain a **Truths** tab.

### Sessions stay open

**End Session** is gone. Every session, including one you ended in an earlier build, can be
edited, gain scenes, and save.

### Updates in the app

When a new version is found, Abstractica shows it in its own window and downloads it straight
away, with a progress bar. On macOS and Linux it installs when the download finishes; **Restart
Now** starts the new version and **Later** leaves it for your next launch. On Windows the
installer runs only when you choose **Restart Now**, because it closes Abstractica.
**Check for Updates…** uses the same window. Updating from beta 1 to beta 2 still shows beta 1's
plain system dialog; the new window appears from beta 2 onward.

### New tools in the Abstractica sandbox

*Press Your Luck* rolls a pool of dice and keeps the highest. Tarot cards have reversed meanings,
and *Read the Beat* is an oracle that draws from your campaign's tarot deck, so drawn cards stay
drawn. The threat clock and a faction's influence can each trigger a roll on a table when they
move.

### Fixes

- **Quitting saves your typing.** Quit from the menu, with ⌘Q or Ctrl+Q, or by closing the window,
  and the last few seconds of typing are saved first. Quitting from the Dock, logging out, or
  shutting down still doesn't, so wait for **Saved** first.
- **The yes/no oracle answers at the right odds.** It decides Yes or No first, and an "and" only
  sharpens that answer. In Ironsworn and Starforged a match (11, 22 … 99, or 100) is tagged
  **Match**: an extreme result or a twist. Ironsworn reads Yes on high rolls, as its rulebook
  does; Starforged reads Yes low.
- **`/generator` fills in its result**, one field per line, instead of inserting an empty box.
- **Number fields** on entity sheets have their label above, at the height of the drop-downs
  beside them.
- **Credits** name Ironsworn and Delve; Sundered Isles was credited but never included. The
  licence agreement is now version 1.2.

## v1.0.0-beta.1

*Released 20 October 2026* · [Download](https://github.com/elsewares/abstractica-releases/releases/tag/v1.0.0-beta.1)

The first build of 1.0. Everything here is meant to go out as 1.0; the `beta` says it has not yet
been through your hands.

- **Backup and restore.** **Back up your data**, in **Settings**, writes one zip of your campaigns, custom
  oracles, and custom sheets. Restoring never overwrites: it brings campaigns back alongside what
  you have. A build refuses to open data written by a newer one.
- **Starforged moves, finished.** Suffer moves take their own cost, harm and stress open the
  Endure card, rerolls and follow-up rolls resolve on the block, and move chains carry on.
- **Connections** on the Starforged sheet: form one, develop it, test it, and lose it.
- **Legacy tracks as ledger lines**, with − and + to mark a tick by hand. Rank rewards from legacy
  tracks reach the sheet.
- **Progress tracks in play.** The Vows list holds vows only; fights, expeditions, and scene
  challenges live in a strip under the scene bar.
- **Dice.** Click dice to build a roll and edit the notation by hand, in the Dice tab and in
  `/roll`. Matches are called out, with a twist oracle to hand.
- **Help where you are.** Every move block has a **?**, and the first move of a kind offers a
  short tour.
- **Ironsworn generators** for Hazard, Location, Monster, and Threat.
- **Hardening.** A strict content-security policy, a proper bundle identifier (settings and
  licence move across on first launch), and licences that survive a failed re-check.

## v0.9.25

*Released 24 September 2026* · [Download](https://github.com/elsewares/abstractica-releases/releases/tag/v0.9.25)

### Oracles that answer in your campaign's genre

Abstractica's four themed oracles — **Fate**, **Story**, **The World**, and **The Unseen** — are
rewritten. Each one now answers in your campaign's **oracle theme**: Low Fantasy, High Fantasy,
Space Opera, or Cyberpunk. Ironsworn campaigns offer the two fantasy themes, Starforged the two
science-fiction ones, and Abstractica campaigns all four. Choose a theme when you create a
campaign, and change it any time in **Campaign settings**.

- Every answer is two draws, and each draw carries a charge — negative, plain, double-edged, or
  positive — shown by a glyph beside it.
- **Lean** a consult **Favourable** or **Unfavourable** to tilt the answer, or leave it **Open**.
- A new **Oracle gloss** setting shows the meaning behind each draw: **Always**, **On hover**,
  or **Off**.
- In your journal, the two draws sit side by side, and hovering no longer makes the page jump.
- Every line is reworded to read as plain English: no invented hyphenated compounds, no lines
  that staple two clauses together, and consistent title case.

Oracle results already in your journal keep their wording.

### Moves suggest oracles

After you roll a move, the move block offers the oracles that suit it under **Ask**, one click
each. The answer leans with your result: favourable on a strong hit, open on a weak hit,
unfavourable on a miss. 36 moves across Ironsworn, Starforged, and Abstractica have suggestions.
Most point to the themed oracles, so in Ironsworn and Starforged campaigns they appear when the
campaign includes Abstractica Content.

### Smaller changes

- Dice blocks and the `/roll` command use the Dice tab's d20 icon, and suggested-oracle buttons
  use the oracle icon.

## v0.9.20

*Released 19 September 2026* · [Download](https://github.com/elsewares/abstractica-releases/releases/tag/v0.9.20)

The first public release of Abstractica.

### What's in it

- **The Chronicle** — a block editor where your story and your game log are one document. Type
  `/` to ask an oracle, roll on a table, make a move, or roll dice, and the result lands in your text.
- **Three game systems** — **Ironsworn** and **Starforged**, with their moves, oracles, and
  assets; and **Abstractica**, a system-neutral sandbox with clocks, timers, decks, and custom
  character sheets for any game you play.
- **Abstractica Content** — original oracles and tables you can add to Ironsworn and Starforged
  campaigns.
- **Entities** for the people, places, and things in your story, **progress tracks** and
  **vows**, Starforged's **truths**, and **generators and procedures**.
- **Offline, with no account.** Your campaigns are plain files in `~/.abstractica`.
- **Free with one campaign.** A license unlocks unlimited campaigns on 2 computers.
- **Automatic updates.** Abstractica checks at startup and asks before installing.
- Downloads for macOS (Apple Silicon and Intel), Windows 10 and 11, and Linux (x64 and arm64,
  as `.deb`, `.rpm`, and AppImage).

### Fixes in this build

- **Windows:** opening the character sheet or Help no longer produces a blank window that
  freezes Abstractica.
- **Windows:** drop-down menus follow Abstractica's light or dark theme.
