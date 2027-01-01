Model: `qwen2.5-coder:3b` · run 43 · 2027-01-01 09:56 UTC

# codeguild bench: 0/1 runs passed

Profile `ci`: frontier = ollama/qwen2.5-coder:3b, coder = ollama/qwen2.5-coder:3b, reasoner = ollama/qwen2.5-coder:3b, cheap = ollama/qwen2.5-coder:3b

| run | result | tasks accepted | tests after merge | hidden checks | time | calls | tokens in/out | cost |
|---|---|---|---|---|---|---|---|---|
| 1 | FAIL | 0/3 | pass | 1/5 | 12.9 min | 19 | 30,053/10,848 | $0.0000 |

## What went wrong

- run 1, T1 Add multiply function (3 rounds): tests: EXISTING TESTS REMOVED (you must keep all pre-existing code and tests): bench/run-1/test_app.py::test_add
- run 1, T2 Add subtract function (0 rounds): not reached
- run 1, T3 Add divide function (0 rounds): not reached

Traces (send these with the report):

- run 1: `/home/runner/work/guild/guild/bench/run-1/.codeguild/runs/20270101-094347-7a79e7/trace.jsonl`
