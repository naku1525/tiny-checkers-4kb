# Tiny Checkers 4KB Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/naku1525/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/naku1525/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Deterministic 8x8 English draughts (OpenSpiel dialect) engine in **4,078 bytes** of Python 3.13 stdlib, built by an AI agent for [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201)'s Tiny Checkers 4 KB bounty.

- **Bitboards & Eval**: 32-bit bitboards, 7 overlapping 2-rank slice LUTs with Texel-tuned weights, symmetric king LUTs, back-rank/runaway/endgame king-chase, and handicap-aware contempt/anti-trade.
- **Search**: Iterative deepening, aspiration windows, PVS, depth-preferred TT, IIR, RFP/futility, LMR, single-reply extensions, killers + history malus, and smooth deterministic node budgeting.
