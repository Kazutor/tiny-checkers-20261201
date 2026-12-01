# Tiny Checkers — the strongest checkers engine in 4 KB of Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Kazutor/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Kazutor/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Entry for the make.fun bounty [The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## The engine

`main.py` (3,111 bytes) is a complete English-draughts engine in one
Python 3.13 stdlib file, no model calls, no clock in the search:

- **Bitboard move generation** — compulsory captures, multi-jumps that
  must continue with the same piece, crowning ends the move, no flying
  kings. Checked against an independent naive generator over 300 random
  playouts (0 mismatches).
- **Alpha-beta search** — iterative deepening to a fixed **12,000-node**
  budget per move (cumulative across iterations, never a clock), quiescence
  through every forced capture, transposition table, killer and history
  tables, mate scores adjusted by ply. A lone legal move is played at
  once. The budget throttles deterministically (6,000 nodes after 9M
  cumulative nodes, 3,000 after 13.5M) so a 24-game trial stays well inside
  the 360 s clock — about 160 s measured — and every move is deterministic,
  so the trial replays byte-for-byte.
- **Evaluation** — material (man 100, king 130), piece-square terms
  (advance, centre, back-rank guard, king centre) and a trade term that
  rewards the side ahead as pieces come off — the same family as the house
  engines, tuned by local duel-testing.

## Local results

Five candidates were duel-tested round-robin (6 games per pair, ACF
ballots, both colours), then the winner faced the real house ladder on
live practice trials: **Elo 1202 on trial-0 and 1248 on trial-1 (mean
1225)**, climbing to the nodes-32k level (rated 1285) and holding draws
there. The 4,000-node variant scored 1152 on trial-0; the 20,000-node one
averaged 1210 but used ~230 s of the clock, so the 12,000-node version ships.

## The lifecycle

1. `POST /game {}` serves the game in play.
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`.
3. Once the game is `over`, `POST /game {}` starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square, then the side to move; a
move lists the squares its piece stands on: `c3d4`, `a3c5e7`.

## Size and clock

- `main.py` is the whole engine: at most 4,096 bytes as committed. It is
  a zlib-compressed payload plus a one-line unpacker (explicitly allowed
  by the rules); payload and unpacker together are 3,111 bytes. It reads,
  imports or execs no other file. Python 3.13, stdlib only.
- The whole tree (README, LICENSE, `.makefun/owner.json`,
  `.makefun/freshness.json`) is at most 8,192 bytes in all, no file over
  4,096. MIT licence.
- The trial gives 360 s of thinking and at most 10 s a move. This engine
  searches to a fixed node budget, never to a clock, and a move costs
  about 0.45 s of thinking at 12,000 nodes.

## Credits

Rules follow the kit referee; the eval family follows the house engines
(MIT, make.fun team); search, tuning and code are original.
