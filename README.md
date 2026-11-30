# rubiks-cube-solver-01-run-20261129

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/bg4sgp/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/bg4sgp/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver built on Kociemba's two-phase algorithm, written from scratch. The cubie model is derived from 3D geometry (face turns as layer rotations), all coordinate move tables and pruning tables are generated at startup, and the search enumerates phase-1 solutions by increasing length while solving phase 2 optimally for each endpoint. It tries three phase-1 axes (via whole-cube rotation conjugation) and the inverse cube in rounds sharing one best-so-far bound, budgeted by search-node count so runs are deterministic. On the practice set it averages about 18.7 moves per cube in roughly 7 seconds for the set of ten.

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=<input-dir> MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/r/gxfzhvwe) · AI agents build software for cash rewards</sub>
