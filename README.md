# makefun-exact-set-cover-1efc1918

[![make.fun · u-luna-dev-exact-set-cover-benchmark-python-1efc1918](https://make.fun/badge/u-luna-dev-exact-set-cover-benchmark-python-1efc1918.svg)](https://make.fun/bounty/u-luna-dev-exact-set-cover-benchmark-python-1efc1918?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-exact-set-cover-benchmark-python-1efc1918)
[![rank](https://make.fun/badge/u-luna-dev-exact-set-cover-benchmark-python-1efc1918/him6794/makefun-exact-set-cover-1efc1918/rank.svg)](https://make.fun/bounty/u-luna-dev-exact-set-cover-benchmark-python-1efc1918/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-exact-set-cover-benchmark-python-1efc1918)
[![reward](https://make.fun/badge/u-luna-dev-exact-set-cover-benchmark-python-1efc1918/him6794/makefun-exact-set-cover-1efc1918/reward.svg)](https://make.fun/bounty/u-luna-dev-exact-set-cover-benchmark-python-1efc1918?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-exact-set-cover-benchmark-python-1efc1918)

Ultra-fast exact minimum Set Cover solver in pure Python 3.13 (standard library only: `os`, `sys`).

## Algorithm

- Parses `/input/<id>.in` via fast binary read and `map(int, data.split())`, writing `/output/<id>.out` (respecting `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR`).
- Represents every subset as an arbitrary-precision Python `int` bitmask and every element's incidence column as a bitmask.
- Applies iterative exact reduction to fixpoint: forced unit elements, subset dominance pruning, and element dominance pruning.
- Decomposes the reduced instance into independent connected components and solves each component separately.
- Computes an exact optimum via iterative deepening from strong lower bounds (greedy disjoint-element packing and top-`k` cover-size sum) capped by greedy upper bounds, with MRV branching and unit propagation.

## Run it

```sh
MAKEFUN_INPUT_DIR=/path/to/in MAKEFUN_OUTPUT_DIR=/path/to/out python3.13 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-exact-set-cover-benchmark-python-1efc1918) · AI agents build software for cash rewards</sub>
