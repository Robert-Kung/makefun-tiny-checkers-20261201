# Tiny Checkers Engine

A deterministic 32-bit bitboard checkers engine in <= 4,096 bytes of Python 3.13 standard library.

## Features
- 32-bit bit-parallel move and capture generation (OpenSpiel rules)
- Iterative deepening Principal Variation Search (PVS) with transposition table, quiescence search, aspiration windows, killer/history move ordering, and LMR
- O(1) bitboard evaluation with material, trade bonus, center/back-rank/advancement structure, mobility, endgame mop-up distance, double-corner control, and 40-ply draw-aware contempt
- Fixed deterministic node budgets (zero wall-clock dependency)
