# TANUKI TUMBLE

**An action game for the Sharp MZ-2000**  ·  Ver 1.00  ·  (C) 2026 NEZIPOP powered by Claude

[日本語](README.md)

![Title screen](images/title.png)

Ride the rolling logs, kick them at your enemies and climb the vines to reach the big tanuki's mansion at the top of the mountain. 5 stages, 11 screens. All the art, levels and music are original.

- Ride a log, or press down to kick it into an enemy
- Three nuts on every screen; collect them all and a flag rises at the goal
- Pits, boars, bees, a slippery icy ridge, a fort of little tanukis, and the big tanuki himself
- Three-voice chord music (title, stage start, clear, miss, game over, boss defeated)
- Colour version and green-monitor version

| 1-1 | 5-2 |
|---|---|
| ![1-1](images/stage1-1.png) | ![5-2](images/stage5-2.png) |
| **The flag is up** | **Ending** |
| ![Flag](images/flag.png) | ![Ending](images/ending.png) |

## Download

Get `TANUKI_TUMBLE_V100.zip` from [Releases](../../releases/latest).

| File | Contents |
|---|---|
| `TANUKI_TUMBLE.mzt` | Colour version |
| `TANUKI_TUMBLE_GM.mzt` | Green-monitor version |
| `README_JP.txt` / `README_EN.txt` | Manuals (same as this page) |

## How to run

- Load the MZT (tape image) on a real MZ-2000 or in an emulator (load address and start address are both 0000h).
- Use `TANUKI_TUMBLE.mzt` for a colour monitor and `TANUKI_TUMBLE_GM.mzt` for a green monitor. The game itself is the same.
- Tested: in an MZ-2000 emulator (booting from tape with a genuine IPL ROM), all screens and the ending. **Not yet tested on real hardware** (colours, pitch, the green-monitor version's legibility, the ~28 frames per second timing). If it does not work for you, please tell me in Issues.

## Controls

| Key | Action |
|---|---|
| 4 / 6 | Walk left / right |
| 8 / 2 | Climb up / down a vine (2 while on a log kicks it) |
| SPACE | Jump (start on the title screen) |

## How to play

- A log that hits you is a miss, but if you land on it, it carries you. Press 2 while riding to kick it away.
- Hitting logs and enemies scores points; breaking several in a row builds a chain bonus.
- Collect the 3 nuts on a screen to raise the flag at the goal, then touch it to move on.
- Running out of time, enemies and pits cost a life (a warning sounds at 10 seconds left). An extra life at 20000 points.
- In 5-3, ride a log on the roof and kick it at the big tanuki. Three hits win.
- After the ending, YES starts a second round (score and lives carry over); NO returns to the title.

## Music

The WAV files in `music/` are the in-game tunes played through a model of the MZ-2000's speaker (not recordings of real hardware).

## Version history

- **Ver 1.00** (2026-12-XX): First release.

## Terms of distribution

- This software is freeware. It is free to play.
- You may redistribute it freely, as long as the MZT files and the manuals are passed on unchanged.
- For commercial distribution (sale, magazine cover disks, etc.), please contact the author first.
- The author accepts no responsibility for any damage arising from the use of this software.
- Made with the help of AI, including Claude.
- MZ-2000 and MZ-2200 are trademarks of Sharp Corporation.

See [LICENSE.txt](LICENSE.txt) for details. Bug reports and messages: [Issues](../../issues).

## Staff

NEZIPOP powered by Claude
