Model: `qwen2.5-coder:3b` · run 15 · 2026-12-04 03:35 UTC

# codeguild bench: 0/1 runs passed

Profile `ci`: frontier = ollama/qwen2.5-coder:3b, coder = ollama/qwen2.5-coder:3b, reasoner = ollama/qwen2.5-coder:3b, cheap = ollama/qwen2.5-coder:3b

| run | result | tasks accepted | tests after merge | hidden checks | time | calls | tokens in/out | cost |
|---|---|---|---|---|---|---|---|---|
| 1 | FAIL | 1/4 | pass | 1/5 | 26.0 min | 37 | 87,280/14,588 | $0.0000 |

## What went wrong

- run 1, T2 Add subtract(a, b) (2 rounds): tests: EXISTING TESTS REMOVED (you must keep all pre-existing code and tests): bench/run-1/test_app.py::test_add
- run 1, T3 Add multiply(a, b) (0 rounds): not reached
- run 1, T4 Add divide(a, b) (0 rounds): not reached

Traces (send these with the report):

- run 1: `/home/runner/work/guild/guild/bench/run-1/.codeguild/runs/20261204-030945-09e263/trace.jsonl`
