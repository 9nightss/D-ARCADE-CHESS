# D-ARCADE Chess

A desktop chess game built with Python, Tkinter, and Pillow. The current application pairs a human player as White against a search-based Black AI, with selectable time controls, a configurable board palette, move hints, and an optional diagnostic panel.

This is one of the standalone games in the DILARA / D-ARCADE side project.

## Current application

The current entry point is **`chess_gui_v2.py`**.

The repository also contains `D-ARCADE-CHESS_v2`, an older source snapshot without a Python extension. It is not the current launcher and its feature set does not match the current GUI. The current README describes `chess_gui_v2.py`.

## Features

- **Tkinter chess interface** with an 8 × 8 board and image-based pieces.
- **Human vs AI:** the human plays White and the AI plays Black.
- **Time controls:**
  - Bullet — 1 minute per side, AI search depth 1.
  - Rapid — 10 minutes per side, AI search depth 3.
- **Search-based AI:** material values, piece-square tables, pawn-structure and king-safety terms, move ordering, alpha-beta minimax, quiescence search, and a transposition table.
- **Background AI search:** the search runs on a worker thread so the Tkinter interface can remain responsive.
- **Move feedback:** selected-square and legal-destination highlighting, sound feedback on Windows, and a short move history.
- **Premoves:** queue up to three White moves while the AI is thinking; queued moves are checked when the turn returns.
- **Board palettes:** Crimson, Classic, Slate, and Midnight.
- **Debugger panel:** inspect search depth, node count, elapsed thinking time, evaluation, selected move, FEN-style board placement, and recent move history.
- **Promotion choice:** the human can choose a promotion piece; the AI promotes to a queen.
- **Checkmate and stalemate detection.**

## Requirements

- Python 3
- Tkinter (usually included with standard desktop Python installations)
- Pillow

Install Pillow:

```bash
python -m pip install Pillow
```

On Linux, install the distribution's Tkinter package if it is not already available (for example, `python3-tk` on Debian-based systems). Windows sound feedback uses the standard `winsound` module; on other platforms the game runs without that sound.

There is currently no `requirements.txt`, `pyproject.toml`, or automated test suite in the repository. The GitHub Actions workflow installs Flake8 and Pytest, but the tracked tree does not currently include a test suite or dependency manifest.

## Run

From the repository root:

```bash
python chess_gui_v2.py
```

The mode screen offers the available time controls. Select one and choose **START** to begin.

## Chess rules and current limitations

The current move generator handles ordinary piece movement, check legality, kingside and queenside castling, and promotion. It does **not** currently implement the complete FIDE ruleset.

Known limitations visible in the current source:

- **En passant is not implemented.**
- **Draw-by-repetition and the 50-move / 75-move rules are not implemented.**
- **Castling-right tracking is simplified:** it tracks king/rook movement, but does not fully model every rights-changing event (for example, a rook being captured on its original square).
- The AI's search position handling is simplified for special moves; castling rook movement and promotion state are not fully represented in every simulated search branch. Treat its evaluation and move choice as experimental rather than tournament-grade.
- The displayed move history is an in-session diagnostic aid, not a complete PGN record or export facility.
- AI strength is currently tied to the selected time-control preset; there is no independent difficulty selector.

The project should therefore be considered an experimental chess game/AI demonstrator, not a rules-certified chess engine. For rated or tournament play, use a rules-complete chess library and validate all legal move and draw conditions.

## Project structure

```text
.
├── chess_gui_v2.py              # Current GUI, rules, search, and entry point
├── D-ARCADE-CHESS_v2            # Older source snapshot (not current launcher)
├── pieces/
│   ├── *.png                    # Piece images and UI assets
│   └── neo/                     # Alternate piece artwork
├── .github/
│   └── workflows/
│       └── python-app.yml       # Lint/test workflow
├── LICENSE
└── README.md
```

The application loads piece images from the relative `pieces/` directory. Run it from the repository root so those paths resolve as expected.

## D-ARCADE

Chess is maintained as an independent game repository within D-ARCADE. It is separate from the DILARA desktop environment itself.
