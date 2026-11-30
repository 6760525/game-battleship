# Changes

## Original (October 2021), tag `original` (`1bc135f`)

The original October 2021 course project (`battleship.py`, LF SHA-256 `9c3059034543fe18bd2aac1a9c4dac335829f24bd7f5c725a1fbc72f968143e3`; `Battleship.ipynb`, LF SHA-256 `ed5fc6802f3dd777faaa0c6e38347acf1211c154dd23d7631348a6b9bba6b95a`). Removed when preparing the repository, without changing any code:

- Two SkillFactory course reference archives (`C2.5.zip` and the course plan/reference archive): omitted as third-party course materials.
- Saved cell output (one 44 KB manual playthrough in cell 18) and execution counts in `Battleship.ipynb`: cleared.
- Cell-level metadata and notebook-level Google Colab metadata in `Battleship.ipynb`: removed.

Verification against source: `battleship.py` is byte-for-byte identical to the October 2021 source blob (`f2565bf52b47c532381bd11251961614ad459954`), and all 10 code cells (9 non-empty, 1 empty) of `Battleship.ipynb` are identical to the source notebook.

## 2026

| Commit | Kind | What was wrong | What changed | How it was checked |
| --- | --- | --- | --- | --- |
| `1151701` | `fix` | `AI.ask()` fell off the end and returned `None` when `nextmovearound` had no free orthogonal neighbors (82 of 300 automated games), crashing `Game.loop()` with `AttributeError: 'NoneType' object has no attribute 'x'` | Reset `self.nextmovearound = None` and fell back to a random available cell in `AI.ask()` in both `battleship.py` and `Battleship.ipynb` (marked `# Added in 2026:`) | Reproduced at seed `1002` and across 300 games on `original`; after fix, 500/500 automated games (`seeds 1000..1499`) finished cleanly with 0 `None` returns and 0 errors in both `battleship.py` and `Battleship.ipynb` |
| `c3f8d27` | `fix` | `turn = ~(input(...) != 'N')` applied bitwise `~` to a `bool`, raising `DeprecationWarning` in Python 3.12 (planned error in Python 3.16) | Converted the comparison result with `int(...)` before `~` in `Game.loop()` in both `battleship.py` and `Battleship.ipynb` (marked `# Fixed in 2026:`) | Ran 500 automated games and direct CLI launch (`python -W error::DeprecationWarning battleship.py`) with 0 warnings and exit code `0` |
| `a35f3cf` | `feat` | No zero-setup browser demo for trying the 2021 game without Python | Added a standalone 2026 browser JavaScript port in `demo/index.html` with inlined styles and explicit 2026 attribution | Verified core JS logic in Node.js against the 2021 Python trace: 0 mismatches across 400 fleet placements (4,800 steps), 300 games (8,361 shots), and all 82 stuck-AI positions |
| `docs` commit | `docs` | Repository lacked `README.md`, `CHANGELOG.md`, and `LICENSE` | Added `README.md`, `CHANGELOG.md`, and MIT `LICENSE` with SkillFactory assignment and shared class-structure attribution | Verified clean local clone, Python/Node checks, and `gate.py` (`original` and `release`) |

## Left as written

- `Game.start()` prints the computer's board once before the first turn (`This is an AI board. For test purposes only!`) — kept as originally written in 2021 and documented in `README.md`.
- 6 × 6 board and 7-ship fleet (course assignment specification).
- `VAXIS` defines 7 letters (`A`–`G`) for a 6 × 6 grid (`G` coordinates are rejected as unavailable).
- Custom exception classes inherit from `BaseException` instead of `Exception`.
- Minor spelling typos in October 2021 comments and identifiers (`alife`, `assosiated`, `lifes`) and one empty code cell (cell 17) in `Battleship.ipynb`.
