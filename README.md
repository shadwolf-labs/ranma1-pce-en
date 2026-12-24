# Ranma ½ (PC Engine CD-ROM², NCS 1990) - English translation

English fan translation of *Ranma ½* (らんま½, NCS / Masaya, NSCD 0004) by shadwolf-labs. Version 1.0.
The other two Ranma ½ PC Engine games have their own repositories: [ranma2-pce-en](https://github.com/shadwolf-labs/ranma2-pce-en) (Toraware no Hanayome) and [ranma3-pce-en](https://github.com/shadwolf-labs/ranma3-pce-en) (Datou, Ganso Musabetsu Kakutou-ryuu!).

**Also known as:** Ranma 1/2. **Platform:** PC Engine CD (TurboGrafx-CD / TurboGrafx-16 CD).

![](screenshots/01_title.png)

| | | |
|---|---|---|
| ![](screenshots/02_story.png) | ![](screenshots/03_story.png) | ![](screenshots/04_part.png) |
| ![](screenshots/05_school.png) | ![](screenshots/06_school.png) |  |

## What is translated
- Every spoken line in the voiced cutscenes, as English subtitles (the songs are not subtitled).
- The opening captions and the character introductions.
- The title screen menu (START / PASSWORD / BATTLE MODE), "Translation by shadwolf-labs" on the title.
- The eight PART title cards, battle mode, the password and Game Over screens.
- The signs, notes and letters shown in the cutscenes, as captions.
- The ending credits: staff, cast and songs.
- Names follow the official English (Viz) versions.

## Needs the Super System Card 3.0
The translation requires the Super System Card 3.0 (a Super CD-ROM², a Duo, or a System Card 3.0 / TurboGrafx
Super System Card 3.0; the Japanese and US cards both work). This is a change from the original game, made
necessary by the translation: the English subtitles, text and the code that shows them live in the extra memory
(Super RAM) that only the 3.0 card has. On an older card the game shows a message saying so and goes no further.

## Patching
Download the patches from the [v1.0 release](https://github.com/shadwolf-labs/ranma1-pce-en/releases/tag/v1.0) and apply
them with an xdelta patcher (Delta Patcher, xdelta3, xdeltaUI or Rom Patcher JS):

- **Redump set** "Ranma 1-2 (Japan)" ([redump 31785](http://redump.org/disc/31785/), 55 tracks): apply the Track 02 patch to
  the Track 02 .bin. Original Track 02 CRC32 `7ae3e904`. Only the data track changes; the audio tracks and the .cue stay as they are.
- **Single .bin** of all 55 tracks (638,819,664 bytes, CRC32 `22cbc277`, e.g. from `chdman extractcd`): apply the single-bin patch.

Full instructions and all checksums (original and patched) are in `README.txt` in the release; the zip has
every file with its full name.

## This repository
The tools used to make the translations of all three games (Python): subtitle engines for the voiced scenes
(`tools/r1_engine.py`, `tools/r2_engine.py`, `tools/r2_subs.py`, `tools/r3_engine.py`), the memory surveys that
decide where each subtitle can go (`tools/vsurvey.py`, `tools/r1_params.py`), picture and text patches, disc
builders (`tools/r1_build.py`, `tools/r2_build.py`, `tools/r3_build.py`), emulator test automation
(`tools/gg.py`, Geargrafx) and the release patch maker (`tools/make_release.py`). Technical notes in `NOTES.md`,
translation and engineering decisions in `docs/DECISIONS.md`, names in `docs/GLOSSARY.md`. No game data or game
script is included.
