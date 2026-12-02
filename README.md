# Tiny checkers engine

An 8x8 English-draughts engine in 4 KB of Python: alpha-beta search with
iterative deepening, a transposition table, killer/history move ordering and
capture quiescence, under a fixed node budget per move (deterministic, no
clock). It plays the house ladder through the env at `MAKEFUN_ENV_URL`.

## Files

- `main.py` — the whole engine, 3,461 bytes. It is the packed form of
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

## How it searches

Bitboard board (black/white/king masks), material 100/130 plus
piece-square tables and a trade-when-ahead term, fixed node budgets that
depend only on the position (more nodes in the endgame, fewer in very long
games) so a trial's 360 s clock is respected and every replay plays the
same moves.
