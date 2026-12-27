Model: `qwen2.5-coder:3b` · run 38 · 2026-12-27 10:42 UTC

# codeguild bench: 0/1 runs passed

Profile `ci`: frontier = ollama/qwen2.5-coder:3b, coder = ollama/qwen2.5-coder:3b, reasoner = ollama/qwen2.5-coder:3b, cheap = ollama/qwen2.5-coder:3b

| run | result | tasks accepted | tests after merge | hidden checks | time | calls | tokens in/out | cost |
|---|---|---|---|---|---|---|---|---|
| 1 | FAIL | 1/3 | pass | 1/5 | 115.6 min | 74 | 245,796/24,850 | $0.0000 |

## What went wrong

- run 1, T2 Add subtract(a: int, b: int) -> int to app.py returning a-b; add test_subtract in test_app.py covering 5-3 and 0-5. (2 rounds): tests: test_app.py: NameError: name 'patch' is not defined; EXISTING TESTS REMOVED (you must keep all pre-existing code and tests): bench/run-1/test_app.py::test_add
- run 1, T3 Add divide(a: int, b: int) -> int to app.py returning a/b; add test_divide in test_app.py covering 6/2 and 10/5. (0 rounds): not reached

Traces (send these with the report):

- run 1: `/home/runner/work/guild/guild/bench/run-1/.codeguild/runs/20261227-084636-1fe32c/trace.jsonl`
