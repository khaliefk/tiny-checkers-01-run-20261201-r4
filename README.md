# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/khaliefk/tiny-checkers-01-run-20261201-r4/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/khaliefk/tiny-checkers-01-run-20261201-r4/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python,
written for the [make.fun tiny-checkers-01-run-20261201 bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).
Black moves first; captures are compulsory, multi-jumps continue with the
same piece, and a man that crowns ends the move. It plays the house gauntlet
through the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`).

## How it plays

- 64-bit bitboards with shift-based move generation; captures follow
  multi-jumps to the end.
- Principal-variation search with late-move reductions and iterative
  deepening under a node budget that grows as pieces come off: 8,200 +
  (24 − pieces) × 520 nodes a move (8,200 at 24 pieces, about 19,600 in
  a bare endgame). The budget is counted, never timed, so a replay makes
  the same moves.
- Transposition table keyed by an incremental Zobrist hash (the no-capture
  counter is in the key, since the 40-ply draw rule makes it matter) with
  depth-preferred replacement. Move ordering: table move, captures by
  victim value, killers, crowning, then a history table aged every move.
- The search runs on through forced captures past its depth, so a leaf is
  never a position with a capture still to make.
- Eval: man 100, king 150, piece-square terms for advance, centre files
  and back-rank guard, king centralisation, mobility, support, and a
  material term that grows as pieces come off. The material and
  piece-square part is updated incrementally by the search.
- `main.py` holds the engine as a zlib/base85-packed payload (the rules
  count a compressed payload with its unpacker toward the cap) and unpacks
  to about 5.7 KB of Python 3 standard library only.

## Local checks

Move generation matches published perft counts (7, 49, 302, 1469, 7361,
36768) and an independent coordinate-based referee: no mismatches, no
illegal moves. Against the previous version (rated 1100) it played kit
three-move ballots, colours alternating, at the shipped budget
(8,200 + 520 a piece): 40 games won 7, drew 30, lost 3 (0.550, +35 Elo);
a repeat 20-game check won 4, drew 15, lost 1 (0.575, +53 Elo). On the
kit practice trial (360-second clock) at the same budget: Elo 1251
(won 3, drew 17, lost 4), no clock deaths.

## Credit

Rules follow the kit starter. The evaluation shape is my own, informed by
the house engines' description in the kit rules and by checkers-lite (MIT,
ljiang9/checkers-lite), whose depth-7 port is the house baseline.
MIT licensed, see LICENSE.
