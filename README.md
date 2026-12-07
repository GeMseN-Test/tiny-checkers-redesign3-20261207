# Tiny Checkers Redesign 3 — NNUE Residual in 4 KB

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![entry](https://make.fun/badge/tiny-checkers-01-run-20261201/GeMseN-Test/tiny-checkers-redesign3-20261207.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/GeMseN-Test/tiny-checkers-redesign3-20261207/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/GeMseN-Test/tiny-checkers-redesign3-20261207/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python for the
[make.fun Tiny Checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201):
padded-bitboard move generation, fail-soft PVS search with transposition
table, LMR, reverse futility pruning and history ordering at a fixed node
budget, and an evaluation that adds a small 4-bit-quantized NNUE residual
on top of a Texel-tuned linear piece-square evaluation. Deterministic:
fixed nodes, no clock, no randomness. Python 3.13 standard library only.
