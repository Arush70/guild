Model: `qwen2.5-coder:3b` · run 37 · 2026-12-26 08:51 UTC

# codeguild bench: 0/1 runs passed

Profile `ci`: frontier = ollama/qwen2.5-coder:3b, coder = ollama/qwen2.5-coder:3b, reasoner = ollama/qwen2.5-coder:3b, cheap = ollama/qwen2.5-coder:3b

| run | result | tasks accepted | tests after merge | hidden checks | time | calls | tokens in/out | cost |
|---|---|---|---|---|---|---|---|---|
| 1 | FAIL | 0/3 | pass | 1/5 | 14.1 min | 20 | 49,339/6,550 | $0.0000 |

## What went wrong

- run 1, T1 Add multiply(a: int, b: int) -> int to app.py returning a*b; add test_multiply in test_app.py covering 2*3 and 0*5. (2 rounds): tests: test_app.py; EXISTING TESTS REMOVED (you must keep all pre-existing code and tests): bench/run-1/test_app.py::test_add
- run 1, T2 Add subtract(a: int, b: int) -> int to app.py returning a-b; add test_subtract in test_app.py covering 5-3 and 10-0. (0 rounds): not reached
- run 1, T3 Add divide(a: int, b: int) -> int to app.py returning a/b; add test_divide in test_app.py covering 10/2 and 5/0. (0 rounds): not reached

Traces (send these with the report):

- run 1: `/home/runner/work/guild/guild/bench/run-1/.codeguild/runs/20261226-083731-e8220c/trace.jsonl`
