# Nonogram solver — make.fun entry

Entry for [nonogram-solver-01-run-20261202](https://make.fun/bounty/nonogram-solver-01-run-20261202)
(Build the best nonogram solver, $150 over 50 places, free to enter).

One program, `main.ts` (Node 22, standard library only), answers a set of
10 nonogram puzzles in a single run: exact DP line solving to a fixed point,
probing (every unknown cell tried both ways), then depth-first search over
line solving with probing at every node. All budgets are counted in line
solves (work), never the wall clock, so two runs write identical bytes.

- Input: `/input/<id>/puzzle.txt` — `<width> <height>`, then one clue line
  per row, then one per column (`0` = empty clue).
- Output: `/output/<id>/solution.txt` — one line per row, `#` filled,
  `.` empty. An unsolved puzzle is still answered with its best partial
  grid in the stated format.

Local test on the kit's practice set: **600,000 / 1,000,000** (solves 6 of
10; the house baseline line-guess 1.0.0 scores 200,000 on the same set),
in ~18 s of the 60 s wall budget, deterministic across runs.

License: MIT.
