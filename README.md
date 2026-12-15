# Tic Tac Toe Game (Python)

A console-based **Python** implementation of classic **Tic Tac Toe** supporting **Player vs. Player (PVP)** and **Player vs. Computer (PVC)** modes on a $3 \times 3$ grid (positions `1–9`), complete with JSON high-score persistence and **Matplotlib** win/draw/loss pie charts.

## Key Features

- **Game Modes & AI Difficulty:** Play locally in PVP mode (`X` vs. `O`) or challenge the computer in PVC mode with **Moderate** (random moves) and **Hard** (strategic win/block logic) difficulty levels.
- **Input Validation & Replay Flow:** Validates move ranges and prevents overwriting occupied cells, with replay/quit prompts after each round.
- **Persistent JSON High Scores:** Saves match outcomes across sessions in JSON and safely resets defaults if the file is missing or corrupted.
- **Data Visualization:** Generates pie charts with Matplotlib showing win, draw, and computer/player outcome distributions for PVP and PVC modes.

## Repository Contents

- `Code.ipynb` — Jupyter Notebook containing the Python game implementation, AI move logic, JSON score handling, and Matplotlib visualization.
- `Report.pdf` — Project report covering design, game rules/requirements, sample gameplay, Matplotlib charts, challenges/solutions, and future improvements.
