Model: `qwen2.5-coder:3b` · run 11 · 2026-11-29 11:08 UTC

# codeguild bench: 0/1 runs passed

Profile `ci`: frontier = ollama/qwen2.5-coder:3b, coder = ollama/qwen2.5-coder:3b, reasoner = ollama/qwen2.5-coder:3b, cheap = ollama/qwen2.5-coder:3b

| run | result | tasks accepted | tests after merge | hidden checks | time | calls | tokens in/out | cost |
|---|---|---|---|---|---|---|---|---|
| 1 | FAIL | 1/3 | pass | 2/5 | 49.2 min | 47 | 125,152/12,222 | $0.0000 |

## What went wrong

- run 1, T2 Add multiply function (3 rounds): tests: test_app.py; EXISTING TESTS REMOVED (you must keep all pre-existing code and tests): bench/run-1/test_app.py::test_add, bench/run-1/test_app.py::test_subtract
- run 1, T3 Add divide function (0 rounds): not reached

Traces (send these with the report):

- run 1: `/home/runner/work/guild/guild/bench/run-1/.codeguild/runs/20261129-101920-bab847/trace.jsonl`
