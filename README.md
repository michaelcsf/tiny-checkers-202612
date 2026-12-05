# Tiny Checkers 4 KB Python Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/michaelcsf/tiny-checkers-202612/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/michaelcsf/tiny-checkers-202612/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Standalone Python 3.13 English draughts engine (`main.py`, 4,082 bytes) for [The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201).

- 36-bit ghost-square bitboard with exact 2- and 3-piece endgame tablebase
- 20-unit dual-perspective SCReLU SWAR-NNUE with incremental big-integer accumulator
- Deterministic PVS alpha-beta search, cross-NC TT, killer/history ordering, 1.17M visits/game
