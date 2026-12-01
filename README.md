# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Robert-Kung/makefun-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Robert-Kung/makefun-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 32-bit bitboard checkers engine in <= 4,096 bytes of Python 3.13 standard library for [make.fun's tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## Highlights
- 32-bit bit-parallel move & capture generation (OpenSpiel rules)
- Iterative deepening PVS with transposition table, quiescence, IIR, LMR, FP/LMP, killer/history gravity
- Dynamic 40-ply draw-aware contempt, double/single-corner endgame control, runaway man & opposition eval
- 100% deterministic node budgets (zero wall-clock dependency)
