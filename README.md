# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/khaliefk/tiny-checkers-01-run-20261201-r4/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/khaliefk/tiny-checkers-01-run-20261201-r4/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine for the [make.fun tiny-checkers-01 bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201). English draughts: compulsory captures, multi-jumps completed, men capture forward only, crowning ends the move. All of it fits in `main.py` at 4091 bytes, stdlib only.

## How it works

The board lives in four 64-bit integers (men and kings per side). Move generation uses bit shifts: shift-and-mask patterns find jumpers, a depth-first walk expands multi-jumps, and quiet moves come from shifted target sets. Moves are packed into single integers (from, to, crown flag, captured set).

Search is negamax with principal variation search, late move reductions, null-move pruning, razoring near the frontier, and a capture-only quiescence search (captures are compulsory, so there is no stand-pat). A transposition table with incremental Zobrist keys (side to move and the no-capture counter are part of the key) uses depth-preferred replacement. Ordering runs table move, captures by victim value, crowning moves, killers, then history.

Evaluation counts material (man 100, king 150) scaled up as pieces leave the board, piece-square tables, mobility, and a bonus for supported men. The 40-ply no-capture draw gets a small contempt term so a winning side keeps pressing.

Time control is a fixed node budget, 9200 + (24 - pieces) * 580 nodes per move. No clocks, no randomness: the same position always gives the same move.

## Measured results

- Perft from the start position, depths 1 to 6: 7, 49, 302, 1469, 7361, 36768.
- Move generation cross-checked against an independent referee on 20109 positions: 0 mismatches.
- Head-to-head against the previous entry (server Elo 1100), 80 ballot games at the shipped budget: 15 wins, 56 draws, 9 losses, about +26 Elo.
- Kit trial-0 (24 games): 8 wins, 10 draws, 6 losses, Elo 1143, no clock deaths.

## Run

`python3 main.py` with `MAKEFUN_ENV_URL` set. MIT licensed.
