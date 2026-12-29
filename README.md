# Marionette Company (PS1) English translation v1.0.1

An unofficial fan translation patch for **Marionette Company** (Marionette Company / マリオネットカンパニー).
It contains only the changes to the game's files, not the game. You need your own copy of
**Marionette Company (Japan)** (SLPS-02058), the Redump version.

Marionette Company is a simulation game from Micro Cabin, released in Japan in 1999 for the PlayStation. You find a broken girl-type marionette crying for help in a cardboard box in Kousa, the city of marionette technology, and spend six months bringing her back to life. Then the real six months begin: an office job by day, a lab by night, and a marionette who learns a little more about being human every time you talk to her. This release has the full game in English.

The hero is a 24-year-old office worker who lives alone in Fujimi and gave up on becoming a marionette engineer long ago. One rainy evening in Kousa he finds a stray marionette in a cardboard box. She has no memories and nobody knows where she came from. With the help of Yuuki, his late mother's best friend and an engineer herself, he rebuilds her and takes her home. From October to the end of March he works by day, builds parts in his lab at night, and talks with her in the living room. What she becomes depends on the time he gives her.

**[Download the patch (v1.0.1)](https://github.com/suddenlythis/marionette-company-psx-english/releases/tag/v1.0.1)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen">
</p>

## Progress

Version 1.0.1: the whole game in English, from the prologue and every event to the Communication talks, the menus, the Lab, the shops, the calendar and the text card in the opening movie.

| Area | Status | Details |
|---|---|---|
| English text system | Done | The game's own half-width font draws the English. A line holds 36 letters and the window shows three lines |
| Story | Done | The prologue, every event, every Communication talk at every KIZUNA level, the town and shop scenes, the part-time jobs and all of the endings |
| Menus and system text | Done | The menus, the Lab, parts, elements and items with their descriptions, the status pages, the shops, save and load, the name tags |
| Name entry | Done | An English letter grid with upper and lower case, digits and a few symbols, up to six letters a name |
| Pictures with text | Done | The clock's weekday tiles, the six calendar pages, the Memories Album buttons and two signs in the town pictures |
| Movies | Done | The text card in the opening movie |
| Tested on | DuckStation | |

## About the game

| | |
|---|---|
| Released | 20 May 1999, Japan only |
| Genre | Simulation |
| Players | 1 |
| Publisher | Micro Cabin |
| Developer | Micro Cabin |
| Platform | PS1 |
| Product code | SLPS-02058 |

It was never released outside Japan.

The hero is a 24-year-old office worker who lives alone in Fujimi and gave up on becoming a marionette engineer long ago. One rainy evening in Kousa he finds a stray marionette in a cardboard box. She has no memories and nobody knows where she came from. With the help of Yuuki, his late mother's best friend and an engineer herself, he rebuilds her and takes her home. From October to the end of March he works by day, builds parts in his lab at night, and talks with her in the living room. What she becomes depends on the time he gives her.

## Screenshots

| | |
|---|---|
| ![The title menu](screenshots/02_title_menu.png) | ![Entering the hero's name](screenshots/03_name_entry.png) |
| ![The first scene, dinner at Yuuki's house](screenshots/04_first_dialogue.png) | ![A rainy evening in Kousa](screenshots/05_kousa_street.png) |
| ![The marionette in the cardboard box](screenshots/06_the_box.png) | ![Rebuilding the marionette in the lab](screenshots/07_lab_scene.png) |
| ![The marionette's first words](screenshots/08_first_words.png) | ![Asking Yuuki about the new job over the phone](screenshots/09_phone_menu.png) |
| ![A workday morning, with the date, clock and money panel](screenshots/10_morning.png) | ![Choosing where to go](screenshots/11_where_to.png) |
| ![Choosing a topic for Communication](screenshots/12_communication.png) | ![A TIPS panel explains a keyword](screenshots/13_tips.png) |
| ![A choice during Communication](screenshots/14_choice.png) | ![The living room menu](screenshots/15_living_room.png) |
| ![The marionette's Basic Status page](screenshots/16_status.png) | ![The Material Status page](screenshots/17_material_status.png) |
| ![The Lab menu](screenshots/18_lab.png) | ![The calendar for October](screenshots/19_calendar.png) |
| ![Saving the game](screenshots/20_save.png) |   |

## How to patch

Short version: patch your `Marionette Company (Japan) (Track 01).bin` with the `.xdelta` file and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images. Only Track 01 is patched. Put Marionette Company (English).cue from the zip next to the patched file and your untouched Track 02 to Track 13 files, and open that cue.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- Names are in Japanese order, family name first, and honorifics such as san are kept.
- The two names you enter use English letters. Choose a letter, then upper or lower case. Aa opens the full alphabet, 12 the digits, !? the symbols, SP a space and OK finishes. An empty name gives the defaults Hero and Marionette.
- A highlighted word in the marionette's talk opens a TIPS panel on the right. Select it to hear more.

## What is in English

- The prologue, every event, every Communication talk at every KIZUNA level, the town and shop scenes, the part-time jobs and all of the endings.
- The menus, the Lab, parts, elements and items with their descriptions, the status pages, the shops, save and load, the name tags.
- English name entry with upper and lower case, digits and a few symbols.
- The clock's weekday tiles, the calendar pages, the Memories Album buttons and two signs in the town pictures.
- The text card in the opening movie.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- The dialogue and the menus use the game's own half-width font for English, so a line holds 36 letters.
- The script is longer in English, so it was moved to the end of the data track. Track 01 is a little larger than the original.
- Names are typed on an English letter grid and stored one letter a byte. An empty name falls back to Hero or Marionette.
- The pictures with text listed above were redrawn in English in the style of the original.
- The text card in the opening movie was redrawn in English. The rest of the movie is unchanged.
- The title screen has the English credit above the copyright line.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the text window.
- The katakana reading under the title logo, which is part of the logo art. The logo itself is already in English.
- The staff roll in the ending movie, which is drawn over the ending art.
- The song in the opening movie.
- Small signs inside some background pictures.

## Known issues

- The save list shows the date of a save in wide digits, as the Japanese game does.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0.1 | 2026-12-29 | Fixes the game hanging at boot in Beetle PSX HW in RetroArch. v1.0 works fine in other emulators such as DuckStation but was not working in Beetle PSX HW. The title screen credit now reads v1.0.1. |
| v1.0 | 2026-12-24 | First release. The whole game in English, with the pictures with text redrawn and the text card in the opening movie in English. |

---

This is an unofficial, non-commercial fan work. Marionette Company and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
