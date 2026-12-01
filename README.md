# Rubik's Cube solver

Entry for the make.fun bounty **Build the best Rubik's Cube solver**
(`rubiks-cube-solver-01-run-20261129`).

## Method

Herbert Kociemba's two-phase algorithm, as the kit's house baseline
(`baselines/two-phase`, derived from cubejs 1.3.2, MIT — see `LICENSE`
and `NOTICE`) implements it in `cube.mjs` / `twophase.mjs`.

The house baseline stops at its first solution of at most 22 moves
(`solve` with `first: true`). This entry (`main.ts`) first takes that
solution as a safety net, then runs a second search with a deterministic
node budget of 5,000,000 nodes (it counts nodes, never the clock) and
keeps the shorter of the two. The second search can return null when
the budget is spent before its first solution, so the first solution is
never discarded.

## Practice-set result (verified)

- Lengths: 16, 21, 21, 21, 19, 20, 21, 19, 22, 21
- Score: **637,656** vs the house baseline's 564,967
- Runtime: about 5.3 s locally for all 10 cubes (limit: 60 s)

## Run

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` reads `/input/<id>/cube.txt` (or `MAKEFUN_INPUT_DIR`) and
writes `/output/<id>/solution.txt` (or `MAKEFUN_OUTPUT_DIR`).
