# Tic-Tac-Toe AI — Intelligent Computer Opponent

A complete, professional, responsive Tic-Tac-Toe game in which a human player competes
against an intelligent computer opponent driven by the **Minimax algorithm**. It
demonstrates programming fundamentals, game-state management, artificial intelligence,
algorithm implementation and a polished user interface — a fully functional application,
not a visual prototype.

![Desktop initial view](assets/screenshots/desktop-initial.png)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Objectives](#project-objectives)
3. [Technologies Used](#technologies-used)
4. [Features](#features)
5. [Project Structure](#project-structure)
6. [Installation & Running](#installation--running)
7. [How to Play](#how-to-play)
8. [Game Rules](#game-rules)
9. [Architecture](#architecture)
10. [The Minimax Algorithm (Beginner-Friendly)](#the-minimax-algorithm-beginner-friendly)
11. [Difficulty Levels](#difficulty-levels)
12. [Statistics & Storage](#statistics--storage)
13. [Testing](#testing)
14. [Screenshots](#screenshots)
15. [Browser Support](#browser-support)

---

## Project Overview

Tic-Tac-Toe is a perfect showcase for game-tree search: the board is small (9 cells),
the rules are simple, and the full space of possible games can be examined exhaustively.
This project implements the complete experience around that AI:

- a **modular game engine** that owns the rules and the board state,
- an **AI module** with three genuinely different difficulty policies
  (Easy / Medium / Hard-Minimax),
- a **UI controller** that renders state, animates moves and handles every interaction,
- **persistent statistics** so your record survives page reloads.

Everything runs locally in the browser. There is **no backend, no build step and no
framework** — open one file and play.

## Project Objectives

- Play against an AI-controlled computer, or a second human locally.
- Choose your preferred symbol (X or O).
- Select AI difficulty (Easy, Medium, Hard).
- See the board and game status update in real time.
- Get immediate win / loss / draw feedback with animations.
- Restart games and start new matches instantly.
- Track match statistics across sessions.
- Make the Hard AI *mathematically unbeatable* using Minimax.

## Technologies Used

| Layer | Choice | Notes |
|---|---|---|
| Structure | HTML5 | Semantic layout, ARIA labels, inline SVG icons |
| Styling | CSS3 | Custom properties, Grid, Flexbox, glassmorphism, keyframe animations |
| Logic | Vanilla JavaScript (ES6+) | No frameworks, no dependencies |
| AI | Minimax algorithm | Exhaustive game-tree search with depth scoring |
| Storage | `localStorage` | Safe wrapper with validation + in-memory fallback |
| Sound | Web Audio + generated WAV files | Synthesized assets in `assets/sounds/` |

## Features

**Gameplay**
- Human vs AI and Human vs Human (local two-player) modes.
- Symbol selection (X or O) — X always moves first, so choosing O makes the AI open.
- Three difficulty levels that visibly change AI behaviour.
- Real-time turn indicator (status pill, highlighted player card, header AI chip).
- "AI is thinking…" indicator with an input lock — you cannot click during the AI's turn.
- Immediate win / loss / draw detection, winning-line highlight and animated
  strike-through line, confetti celebration when you win.
- New Game / Play Again controls; changing any setting starts a fresh match (announced by a toast).

**Presentation**
- Dark futuristic theme (`#0B1020`) with glassmorphism cards, purple/cyan accents,
  subtle background glows and grid.
- SVG X and O marks drawn with a stroke animation; ghost hover previews.
- Fully responsive: 3-column desktop → 2-column tablet → single-column mobile.
- Respects `prefers-reduced-motion`; keyboard-accessible cells (real buttons + ARIA labels).
- Optional sound effects (placement, win, lose, draw, UI click) with a mute toggle.

**Persistence**
- Statistics (games, wins, losses, draws, win rate, current/best streak) stored in
  `localStorage`, recorded exactly once per completed match.
- Preferences (mode, symbol, difficulty, sound) persist across reloads.
- Corrupted or missing storage data is sanitized safely; if storage is unavailable the
  app falls back to memory and keeps working.

## Project Structure

```
tic-tac-toe-ai/
├── index.html              # App shell: header, panels, board, overlays
├── css/
│   └── style.css           # Design system, layout, animations, responsive rules
├── js/
│   ├── game.js             # Game engine: board, rules, validation, state (no DOM)
│   ├── ai.js               # Minimax + Easy/Medium/Hard policies (no DOM)
│   ├── statistics.js       # Safe localStorage persistence (no DOM)
│   └── app.js              # UI controller: rendering, events, flow orchestration
├── assets/
│   ├── sounds/             # click / place / win / lose / draw (generated WAVs)
│   └── screenshots/        # Images used by this README
├── tests/
│   └── engine.test.js      # Automated Node.js test suite (zero dependencies)
└── README.md
```

All modules attach to a single `window.TTT` namespace object — there are no scattered
globals, and `game.js` / `ai.js` / `statistics.js` are DOM-free so they run unchanged
in Node.js for testing.

## Installation & Running

**Option 1 — just open it (simplest)**

Double-click `index.html`. Everything works from the local file system.

**Option 2 — serve it locally (recommended for development)**

```bash
cd tic-tac-toe-ai
python3 -m http.server 8080      # or: npx serve .
# open http://localhost:8080
```

**Run the automated test suite** (requires Node.js 14+, no packages to install):

```bash
node tests/engine.test.js
```

There is nothing to build or install — no `npm install`, no bundler.

## How to Play

1. Pick a **mode**: *Human vs AI* (default) or *Human vs Human*.
2. Pick your **symbol**. X moves first. If you choose O, the AI opens the game.
3. Pick a **difficulty**: Easy, Medium or Hard (Hard uses full Minimax).
4. Click any empty cell to place your mark.
5. Finish a match and the result appears over the board — use **Play Again**
   (or **New Game** in the header) for the next round.
6. The **Match Statistics** panel updates after every Human-vs-AI match.
   *Reset Statistics* asks for confirmation before clearing your record.

## Game Rules

- The board is a 3×3 grid; players alternate placing X and O.
- **X always moves first** (standard rule).
- Three identical marks in a row, column or diagonal wins immediately.
- If all nine cells fill with no line, the game is a draw.
- You cannot place on an occupied cell, move out of turn, or move after the game ends —
  the engine rejects all of these (validated in `makeMove`).

## Architecture

| Module | Responsibility | Key API |
|---|---|---|
| `game.js` | Rules & state. Owns the 9-cell board, validates and applies moves, detects winners/draws, alternates turns. | `initializeGame`, `resetGame`, `makeMove(index, player)`, `getAvailableMoves`, `checkWinner`, `isDraw`, `isGameOver`, `switchTurn`, `updateGameStatus`, `getState` |
| `ai.js` | Decision-making. Minimax search plus the three difficulty policies. Never mutates the board it receives — every simulation works on a copy. | `getMove(board, aiSymbol, difficulty)`, `minimax`, `bestMinimaxMove`, `findCompletingMove` |
| `statistics.js` | Persistence. Sanitized load/save, one record per match, streak logic, storage fallback. | `getStats`, `recordResult(outcome)`, `resetStats` |
| `app.js` | UI orchestration. Renders state, wires events, schedules AI turns with a "thinking" delay, animations, sounds, toasts, modal. | internal IIFE; exposes a `window.TTT_DEBUG` hook used by browser tests |

Data flow: **click → `app.js` guard checks → `GameEngine.makeMove` (validated) →
render → win/draw check → AI turn scheduled → `AI.getMove` on a board copy →
`GameEngine.makeMove` → render**. The UI never edits the board directly.

## The Minimax Algorithm (Beginner-Friendly)

Imagine the AI could pause the game and play out **every possible future** — every
move it could make, every answer you could give, all the way to the end. That is
exactly what Minimax does, and in tic-tac-toe that's affordable: there are at most a
few hundred thousand branches.

The AI gives each possible future an **outcome score**:

| Outcome | Score | Why the `± depth` adjustment? |
|---|---|---|
| AI win | `+10 − depth` | Winning sooner scores higher — the AI prefers fast kills |
| Human win | `−10 + depth` | Losing later scores higher — the AI stalls when defeat is unavoidable |
| Draw | `0` | Nobody wins |

Then it walks the tree assuming both sides play perfectly:

- On the **AI's turn** (maximizing layer) it picks the move with the **highest** score.
- On the **your turn** (minimizing layer) it assumes you will pick the move with the
  **lowest** score — it never hopes you blunder.

The move it actually plays is the one whose *worst-case future* is best. Because the
whole tree is searched, the AI discovers forced wins, required blocks and unavoidable
draws *before* committing — which is why Hard difficulty never loses.

**Pseudocode**

```
function minimax(board, depth, isMaximizing):
    winner = checkWinner(board)
    if winner == AI:      return +10 - depth      # prefer faster wins
    if winner == HUMAN:   return -10 + depth      # prefer slower losses
    if board is full:     return 0                # draw

    if isMaximizing:                              # AI's turn
        best = -infinity
        for each empty cell:
            board[cell] = AI                      # simulate on a COPY
            best = max(best, minimax(board, depth + 1, false))
            undo the simulated move
        return best
    else:                                         # human's turn
        best = +infinity
        for each empty cell:
            board[cell] = HUMAN
            best = min(best, minimax(board, depth + 1, true))
            undo the simulated move
        return best
```

In this project (`js/ai.js`) the search always simulates on `board.slice()` copies, so
the real game state can never be corrupted. `bestMinimaxMove` scores every legal move
with `minimax` and picks randomly among equally optimal moves — optimal play with some
variety. The evaluation value at the empty board is exactly `0`, which is the formal
proof that optimal play from both sides draws (asserted by the test suite).

## Difficulty Levels

| Level | Logic | Behaviour |
|---|---|---|
| **Easy** | Random legal move; 25% of the time it "gets lucky" and uses the Medium heuristic. | Beatable by beginners; occasionally plays sensibly. |
| **Medium** | One-move heuristics in priority order: win now → block now → take center → take corner → take side. | Solid but short-sighted — a patient player can trap it with a fork (two threats at once). |
| **Hard** | Full Minimax, every branch explored. | **Optimal. Never loses.** Converts forced wins, always blocks, accepts unavoidable draws. |

The test suite proves the Hard claim two ways: an exhaustive search over *every*
opponent strategy (AI moving first and second) never finds a human win, and 500
random matches against Easy/Medium opponents recorded zero AI losses.

## Statistics & Storage

- Stored under the key `tictactoe-stats-v1`; preferences under
  `tictactoe-prefs-v1`.
- **Recorded once per completed match** — only when the engine reports game over, and
  only for Human vs AI matches (a local two-player game has no meaningful AI record).
- **Streaks**: the current streak counts back-to-back player wins; an AI win or a draw
  resets it. The best streak is the highest value the current streak ever reached.
- **Win rate** = player wins ÷ total games, shown with one decimal.
- **Safety**: parsed data is validated field-by-field (integers ≥ 0), inconsistencies
  are repaired, corrupted JSON resets to defaults, and a blocked/unavailable
  `localStorage` transparently falls back to in-memory storage for the session.

## Testing

Automated suite (`node tests/engine.test.js`, zero dependencies) — **35 tests, all passing**:

- **Engine**: board shape; all 8 winning lines for both symbols; draw & game-over
  detection; move validation (range, invalid player, wrong turn, occupied cell,
  after game over); turn alternation; horizontal/vertical/diagonal wins via the engine;
  a full drawn game; `resetGame` keeps settings; defensive state snapshots;
  structured `updateGameStatus`.
- **AI**: immediate wins taken (Medium & Hard); **blocking verified on all 8 lines**
  (Medium & Hard); center/corner heuristics; Easy always legal (500 samples);
  the AI never mutates the board it is given; `getMove` refuses finished/invalid input;
  Minimax root value from the empty board is exactly `0` (optimal play → draw);
  Hard vs Hard is always a draw; **exhaustive proof that Hard never loses** against
  every possible opponent strategy (as X and as O); Hard vs Easy × 300 and
  Hard vs Medium × 200 random matches with zero AI losses.
- **Statistics**: totals, streaks and win rate over a result sequence; unknown outcomes
  ignored; reset clears storage; corrupted JSON sanitized; missing data defaults;
  persistence across simulated reloads.

Browser verification (headless Chrome, desktop 1440×900 and mobile 390×844):
page loads with **zero console errors**; moves, AI thinking lock, win highlight +
strike line + confetti, result overlays (win / AI win / draw), Play Again keeping
stats, statistics modal reset, mode switching, symbol-O AI-first flow, sound toggle,
preference persistence, occupied-cell rejection and keyboard focus all verified by
scripted interaction and screenshots.

| # | Required scenario | Result |
|---|---|---|
| 1 | Player wins horizontally | Pass (automated) |
| 2 | Player wins vertically | Pass (automated) |
| 3 | Player wins diagonally | Pass (automated) |
| 4 | AI wins correctly | Pass (automated + browser) |
| 5 | AI blocks an immediate winning move | Pass (automated, all 8 lines) |
| 6 | AI recognizes a forced draw | Pass (automated, root value 0) |
| 7 | Full board results in a draw | Pass (automated + browser) |
| 8 | Occupied cells cannot be selected | Pass (automated + browser) |
| 9 | Moves blocked after the game ends | Pass (automated + browser) |
| 10 | Turns alternate correctly | Pass (automated) |
| 11 | Difficulty levels behave differently | Pass (automated + browser) |
| 12 | Statistics update correctly | Pass (automated + browser) |
| 13 | Restart resets the board, preserves statistics | Pass (automated + browser) |
| 14 | Reset statistics clears stored data | Pass (automated + browser) |
| 15 | Mobile interface works correctly | Pass (browser, 390×844) |

## Screenshots

### Fresh game — desktop

![Desktop initial view](assets/screenshots/desktop-initial.png)

### Winning — highlight, strike line and celebration

![You win](assets/screenshots/desktop-win.png)

### Mobile view (390 × 844)

![Mobile view](assets/screenshots/mobile-top.png)

## Browser Support

Any modern evergreen browser: Chrome / Edge / Firefox / Safari (desktop or mobile).
Uses only broadly supported APIs (Grid, Flexbox, `backdrop-filter`, Web Audio,
`localStorage`). If `backdrop-filter` is unavailable the theme degrades gracefully.

## Credits

Built with plain HTML5, CSS3 and vanilla JavaScript — no frameworks, no build step.
Sound effects are original synthesized WAVs generated for this project.
