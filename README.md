# tiny-checkers-v2

A 4 KB English checkers (draughts) engine in pure Python 3.13 stdlib,
built for make.fun's tiny-checkers-01-run-20261201 ($250 pool).

- 32-square bitboard, negamax alpha-beta with PVS, LMR, transposition
  table, killer/history ordering, capture quiescence
- Fixed 7,000-node budget per move: deterministic, no clock, no randomness
- `main.py` is 4,000 bytes (limit 4,096); the whole repo is under 8,192 bytes

Practice trials (kit env): trial-1 Elo 1149, trial-2 Elo 1084, zero timeouts.

Node budget: 7,000 per move (10,000 nodes timed out on trial-1; 7,000 keeps the 360 s clock with margin).
