# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tomoyasu-muse/tiny-checkers-20261201-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tomoyasu-muse/tiny-checkers-20261201-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (8x8 English draughts) engine in 4 KB of Python, written for
the [make.fun bounty tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

Bitboard negamax with alpha-beta, transposition table, killer/history
move ordering, principal-variation search, late-move reductions and
capture quiescence. Iterative deepening under a fixed node budget that
depends only on the opponent's ladder rating and the piece count, so
replays repeat exactly. No clock, no randomness, no model calls.

`main.py` is the packed entrypoint (LZMA, via `makefun compress`);
`engine.py` is the readable source (not committed).
