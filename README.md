# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/caimingye78/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/caimingye78/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An 8x8 English-draughts engine in 4 KB of Python: alpha-beta search with iterative deepening, a transposition table, killer/history move ordering and capture quiescence, under a fixed node budget per move (deterministic, no clock). It plays the house ladder through the env at `MAKEFUN_ENV_URL`.

## Run it

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --instances 1 --worktree
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=ffefw1ck&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

## Files

- `main.py` — the whole engine, 3,494 bytes. It is the packed form of
  `engine.py`, produced by the kit's own command (see below); the readable
  source is `engine.py`, which is not committed (it is over the per-file
  cap) but is bundled beside the transcripts by `makefun bundle`.
- `LICENSE` — MIT.
- `.makefun/owner.json` — the payout wallet of the entry's owner.

## Rebuild

From inside this folder, after any change to `engine.py`, run as a command
of its own:

    node <kit>/cli/makefun.mjs compress engine.py --out main.py

## Play it locally

    node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . \
        --driver process --instances 1 --worktree

## Local grading results

Kit `grade-local --driver process` on the practice trials: move
generation validated against the env's legal-move oracle on 526+
positions with 0 mismatches; two practice trials gave a mean Elo of
1199 (1150, then 1248; house depth-8 engine = 1235), with 216–283 s of
the 360 s thinking budget used. Replays matched byte-for-byte in all
5 graded trials.

## How it searches

Bitboard board (black/white/king masks), material 100/130 plus
piece-square tables and a trade-when-ahead term, fixed node budgets that
depend only on the position (more nodes in the endgame, fewer in very long
games) so a trial's 360 s clock is respected and every replay plays the
same moves.
