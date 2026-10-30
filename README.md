# 8 Puzzle Solver

A desktop application that solves the 8-puzzle (sliding tile puzzle) using several uninformed and informed search algorithms. A Tkinter interface lets you enter an initial and goal state, pick an algorithm, and step through the resulting solution while comparing search statistics.

## Features

- Five search strategies:
  - Breadth-First Search (BFS)
  - A* with Manhattan distance
  - A* with tiles-out-of-place
  - Greedy Best-First Search (GBFS) with Manhattan distance
  - Greedy Best-First Search (GBFS) with tiles-out-of-place
- Custom initial state and custom goal state (entered as 9 digits, `0` for the blank; the default goal is `123456780`).
- Input validation for entered states, and an "unsolvable" message when no solution path is found.
- Step-by-step playback of the solution: Back, Next, fast forward / fast backward, Stop and Reset controls.
- Per-algorithm analysis panel showing nodes expanded, search depth, search cost (number of moves) and running time.
- A heuristic panel showing g(n), h(n) and f(n) values for the displayed state, as applicable to the selected algorithm.

## Tech stack

- Python 3
- Tkinter / `ttk` (GUI), from the Python standard library
- Standard-library modules only otherwise (`heapq`, `collections`, `time`, `math`); there are no third-party dependencies.

## Getting started

### Prerequisites

- Python 3 with Tkinter available. Tkinter ships with most Python installers; on some Linux distributions it is a separate package (for example `python3-tk` on Debian/Ubuntu).

### Run

From the repository root:

```bash
python interface.py
```

(Use `python3` instead if that is how Python 3 is invoked on your system.)

## Usage

1. Click **Enter initial state** and type nine distinct digits from `0` to `8`, where `0` is the blank (for example `123456780`).
2. Optionally click **Enter goal state** to change the target configuration.
3. Choose an algorithm from the **Search Algorithm** drop-down.
4. Click **Solve**.
5. Use **Back**, **Next**, **<<**, **>>**, **STOP** and **Reset** to move through the solution, and read the statistics in the side panel.

## Project structure

```text
.
├── interface.py   # Tkinter GUI and application entry point
├── main.py        # Search algorithms, heuristics and state helpers
└── README.md
```
