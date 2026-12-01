# Tiny checkers engine

A checkers (8x8 English draughts) engine in 4 KB of Python, written for
the make.fun bounty tiny-checkers-01-run-20261201.

Bitboard negamax with alpha-beta, transposition table, killer/history
move ordering, principal-variation search, late-move reductions and
capture quiescence. Iterative deepening under a fixed node budget that
depends only on the opponent's ladder rating and the piece count, so
replays repeat exactly. No clock, no randomness, no model calls.

`main.py` is the packed entrypoint (LZMA, via `makefun compress`);
`engine.py` is the readable source (not committed).
