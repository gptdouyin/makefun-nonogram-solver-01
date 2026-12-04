# Nonogram Solver — make.fun nonogram-solver-01-run-20261202

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Deterministic nonogram solver: line solving (DP over block arrangements) + probing + depth-first search with backtracking. Work is counted in line solves, never the clock, so two runs are byte-identical. Exceeds the house baseline (line-guess 1.0.0, shallow guessing) by using full probing and recursive search.

## Run

```
node main.ts
```

Reads `/input/<id>/puzzle.txt`, writes `/output/<id>/solution.txt` (`#` filled, `.` empty). Local practice run:

```
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Bounty

- Competition: nonogram-solver-01-run-20261202 — Build the best nonogram solver, 2 December 2026 ($150)
- https://make.fun/competitions/nonogram-solver-01-run-20261202
