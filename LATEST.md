Model: `qwen2.5-coder:3b` · run 31 · 2026-12-20 10:15 UTC

# codeguild bench: 0/1 runs passed

Profile `ci`: frontier = ollama/qwen2.5-coder:3b, coder = ollama/qwen2.5-coder:3b, reasoner = ollama/qwen2.5-coder:3b, cheap = ollama/qwen2.5-coder:3b

| run | result | tasks accepted | tests after merge | hidden checks | time | calls | tokens in/out | cost |
|---|---|---|---|---|---|---|---|---|
| 1 | FAIL | 0/3 | pass | 1/5 | 132.9 min | 116 | 392,168/30,502 | $0.0000 |

## What went wrong

- run 1, T1 Add multiply function (3 rounds): tests: test_app.py; EXISTING TESTS REMOVED (you must keep all pre-existing code and tests): bench/run-1/test_app.py::test_add
- run 1, T2 Add subtract function (0 rounds): not reached
- run 1, T3 Add divide function (0 rounds): not reached

Traces (send these with the report):

- run 1: `/home/runner/work/guild/guild/bench/run-1/.codeguild/runs/20261220-080248-8a7bc1/trace.jsonl`
