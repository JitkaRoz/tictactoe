# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the project

Open `tic-tac-toe.html` directly in a browser — no build step, server, or dependencies required.

To launch from the terminal:
```
Start-Process tic-tac-toe.html
```

## Architecture

Single-file app (`tic-tac-toe.html`) — HTML, CSS, and JS are all inline with no external dependencies.

**Game state** lives in four module-level variables: `board` (9-element array, `null | 'X' | 'O'`), `current` (active player), `gameOver` (boolean), `vsCPU` (mode flag).

**Key functions:**
- `init()` — resets board state and DOM for a new game; preserves scores
- `initAll()` — full reset including scores; called once on page load
- `mark(idx)` — places the current player's mark, checks for win/draw, then either switches player or triggers the CPU
- `checkWinner(b)` — pure function; checks `WINS` (8 winning lines as index triples), returns `{ winner, line }`, `{ draw: true }`, or `null`
- `minimax(b, isMax)` / `bestMove(b)` — unbeatable minimax AI; O always maximises, X minimises; no depth limit needed on a 3×3 board

**CSS color tokens** (used throughout):
- `#e94560` — X / red accent
- `#53d8fb` — O / blue accent
- `#1a1a2e` / `#16213e` / `#0f3460` — dark background layers

## Git workflow

Commit with conventional prefixes (`feat:`, `fix:`, `refactor:`, `style:`) and push after every meaningful change:
```
git add <file>
git commit -m "feat: short description"
git push
```

Remote: `https://github.com/JitkaRoz/tictactoe`
