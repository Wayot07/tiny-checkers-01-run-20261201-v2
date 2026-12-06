[![tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Wayot07/tiny-checkers-01-run-20261201-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Wayot07/tiny-checkers-01-run-20261201-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# tiny-checkers-01-run-20261201-v2

The strongest checkers engine in 4 KB of Python — an entry for the
[make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` (4,059 bytes) is the whole engine: negamax alpha-beta with
iterative deepening to 12 plies, a transposition table, killer moves and a
history heuristic, PVS with late-move reductions, quiescence through forced
captures, and a fixed per-move node budget (never a clock), so every trial
replays byte-identically. Standard library only; it talks to the env at
`MAKEFUN_ENV_URL` and plays up to 24 games a trial against the house ladder.

Built fresh on 6 December 2026 for this competition run.
