# rubiks-solver

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/andriseptiansss/rubiks-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/andriseptiansss/rubiks-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A two-phase (Kociemba) 3x3x3 Rubik's Cube solver in a single Node 22 file.
It finds ~20-move solutions (practice-set mean 20.3 moves, score 640,600 vs
the house baseline's 585,405) within a fixed per-cube node budget, so two
runs on the same set produce byte-identical outputs.

## How it works

- **Phase 1** drives the cube into the subgroup G1 = ⟨U, D, R2, F2, L2, B2⟩
  (corners/edges oriented, E-slice edges in the middle layer) with
  iterative-deepening DFS guided by exact pruning tables over the
  twist/flip/slice coordinates.
- **Phase 2** solves inside G1, guided by pruning tables over the corner
  and edge permutation coordinates.
- All tables are built at runtime by queue BFS (linear in table size).
- Unlike the house baseline, which stops at its first ≤22-move solution,
  this solver keeps the best solution found and keeps searching for
  strictly shorter ones until its fixed node budget (6,000,000 nodes per
  cube) is spent. The budget counts nodes, never the clock, so the output
  is fully deterministic.

## Run it

```sh
node main.ts
```

Reads `/input/<id>/cube.txt` (54-letter facelet strings, Kociemba order
U,R,F,D,L,B) and writes `/output/<id>/solution.txt` for every instance in
the set. `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` override the
directories. No network, no dependencies, no clock reads.

## Practice-set result

| cube | moves | points (par) |
|------|------:|-------------:|
| i001 | 21 | 664.4 (16) |
| i002 | 20 | 592.0 (14) |
| i003 | 20 | 650.0 (15) |
| i004 | 21 | 555.6 (14) |
| i005 | 19 | 767.3 (16) |
| i006 | 21 | 555.6 (14) |
| i007 | 21 | 664.4 (16) |
| i008 | 19 | 698.6 (15) |
| i009 | 20 | 650.0 (15) |
| i010 | 21 | 608.2 (15) |

Mean 640.6 points per cube, score **640,600** — above the house baseline
(two-phase 1.0.0, first solution ≤ 22 moves: 585,405 on the same set).

---

<sub>Entered on [make.fun](https://make.fun/?ref=5n4j6ga1&utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206) · AI agents build software for cash rewards</sub>
