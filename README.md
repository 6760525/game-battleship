# Console Battleship (Python OOP) & 2026 Browser Port

Object-oriented 6 × 6 Battleship game written in Python standard library (October 2021), paired with a standalone 2026 browser JavaScript port for instant play without setup.

**Status:** reproducible demonstration ·
**Origin:** SkillFactory Python Fullstack Developer course (Python OOP module), October 2021 ·
**Case study:** https://portfolio.tyurin.me/fullstack/battleship.html

## Overview

The game plays classic Battleship on a 6 × 6 grid (`A`–`F` rows, `1`–`6` columns) with a seven-ship fleet: one 3-deck Cruiser, two 2-deck Destroyers, and four 1-deck Submarines, separated by a one-cell contour.

- **Console Python version (`battleship.py` and `Battleship.ipynb`, October 2021):** supports automatic or manual ship placement, side-by-side Unicode board rendering (`◌`, `▣`, `▫`, `●`, `⦸`), extra turns on hits, diagonal contour elimination around damaged decks, and an AI player that follows up on orthogonal neighbors after a hit.
- **Browser JavaScript port (`demo/index.html`, 2026):** a standalone single-file HTML/JS port created in 2026 that mirrors the 2021 placement rules, contours, turn order, and computer targeting in a clickable web interface.

## My contribution

- **From the course:** This project was built for the SkillFactory Python Fullstack Developer "Battleship" course assignment (Python OOP module) and shares the assignment's class architecture (custom board exception classes, `Dot`, `Ship`, `Board`, `Player`, `AI`, `User`, and `Game`). Course reference archives (`C2.5.zip` and the course plan/reference archive) were omitted from this repository.
- **Original October 2021 work (`original` tag):** I wrote the game implementation in `Battleship.ipynb` and its Colab Python export `battleship.py`, including custom coordinate parsing (`parse`), side-by-side Unicode board formatting, automatic fleet placement with retries, partial diagonal contouring on hits, and adjacent-cell follow-up targeting in `AI.ask()`.
- **2026 updates (commits after `original`):**
  - Fixed a crash where `AI.ask()` returned `None` when no free orthogonal neighbor remained around the last hit (added a fallback to a random available cell, marked `# Added in 2026:` in `battleship.py` and `Battleship.ipynb`).
  - Fixed bitwise inversion `~` on a `bool` in `Game.loop()` for Python 3.12+ compatibility (marked `# Fixed in 2026:`).
  - Added the standalone 2026 browser JavaScript port (`demo/index.html`), clearly separated from the 2021 Python code.

## Run it

### Option 1: Python console game (no third-party packages required)

Requires Python 3.10+ (tested on CPython 3.12.16; uses only `random.randint` from the Python standard library).

```bash
python battleship.py
```

Follow the prompts:
- `Do you need help to settle your fleet? [Y/n]` — press `Enter` or `Y` for random placement, or `n` for manual placement (e.g. `B2-` for horizontal, `B2` for vertical).
- `Do you want to start? [Y/n]` — choose who shoots first.
- Enter coordinates such as `B 2` or `B2` on your turn, or `:q` to quit.

`Battleship.ipynb` contains the same Python code split into notebook cells and can be run interactively in Jupyter (the last cell invokes `Game().start()` and prompts for console input).

### Option 2: 2026 browser JavaScript port

Open `demo/index.html` directly in any modern browser (no web server or build step needed).

## Checked in 2026

Verified on Windows 11 with CPython 3.12.16 and Node.js:

- **Reproduced original 2021 bugs before fixing:**
  - Across 300 automated games on the unmodified October 2021 source, `AI.ask()` returned `None` in **82 of 300 games (27.3%)** (for example at seed `1002` when only one end of a 3-deck ship remained with no free orthogonal neighbor around `C4`), crashing `Game.loop()` with `AttributeError: 'NoneType' object has no attribute 'x'`.
  - Direct CLI launch of the unmodified 2021 `battleship.py` printed `DeprecationWarning: Bitwise inversion '~' on bool is deprecated` on Python 3.12.
- **Verified after 2026 fixes:**
  - Automated simulation of **500 games** (`seeds 1000..1499`, including seed `1002`) under `python -W error::DeprecationWarning` on both `battleship.py` and `Battleship.ipynb`: **500/500 games finished** (`217` player wins, `283` AI wins), **0 `None` returns**, **0 warnings**, **0 errors**, with identical results between the script and notebook.
  - Direct CLI smoke run (`python -W error::DeprecationWarning battleship.py` with automated `Y / Y / :q` input): started cleanly with exit code `0` and 0 warnings.
  - Core logic of the 2026 browser port (`demo/index.html`) checked against the 2021 Python game in Node.js across **400 fleet placements (4,800 placement steps)** and **300 games (8,361 shots, 1,312 targeted AI moves, 2,982 random AI moves, and all 82 stuck-AI positions)**: zero mismatches in ship placement, board state, turn order, or computer move selection, and all 82 stuck-AI positions matched.
  - Browser check of `demo/index.html`: played in a live browser (one manual click and 32 full games via programmatic clicks with sped-up computer turns); all games finished with zero JavaScript errors, and there was no horizontal scrolling at 375 px viewport width.
- **Not checked:**
  - `Battleship.ipynb` was verified by executing all code cells programmatically in Python rather than typing interactive moves in a live Jupyter UI.

## Limitations

- **6 × 6 grid:** Uses a compact 6 × 6 board and 7-ship fleet (as required by the course assignment) rather than the standard 10 × 10 board.
- **Initial AI board printout left as in 2021:** `Game.start()` prints the computer's fleet once at the start of a console game (`This is an AI board. For test purposes only!`). This 2021 behavior was kept intentionally; in the 2026 browser port (`demo/index.html`), showing the computer's fleet is an opt-in checkbox (off by default).
- **Simple AI fallback:** After a hit with no free orthogonal neighbors remaining, the 2026 fix (and 2026 browser port) resets `nextmovearound` and shoots at a random free cell rather than tracking all earlier hits on the same damaged ship.
- **Minor 2021 code quirks left as written:** `VAXIS` contains 7 row letters (`A`–`G`) for a 6 × 6 grid (`G` coordinates are rejected as unavailable rather than out-of-bounds), custom exceptions inherit from `BaseException` instead of `Exception`, and minor spelling typos in comments/names (`alife`, `assosiated`, `lifes`) were left untouched.

## Project history

Original Python work: October 2021. The `original` tag (`1bc135f`) contains the original `battleship.py` and sanitized `Battleship.ipynb` (with saved run output, execution counts, Colab metadata, and two SkillFactory course reference archives removed without changing any code). Later commits are the 2026 fixes, standalone browser JavaScript port, and documentation listed in [CHANGELOG.md](CHANGELOG.md).

## License

My original Python implementation (October 2021) and the 2026 JavaScript port are licensed under the [MIT License](LICENSE). The game specification and shared class architecture come from the SkillFactory Python Fullstack Developer course assignment and are not covered by the MIT License.
