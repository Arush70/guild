Model: `qwen2.5-coder:3b` · run 33 · 2026-12-22 08:54 UTC

# codeguild bench: 0/1 runs passed

Profile `ci`: frontier = ollama/qwen2.5-coder:3b, coder = ollama/qwen2.5-coder:3b, reasoner = ollama/qwen2.5-coder:3b, cheap = ollama/qwen2.5-coder:3b

| run | result | tasks accepted | tests after merge | hidden checks | time | calls | tokens in/out | cost |
|---|---|---|---|---|---|---|---|---|
| 1 | FAIL | 0/3 | pass | 1/5 | 3.0 min | 6 | 9,160/1,233 | $0.0000 |

## What went wrong

- run 1, T1 Add multiply(a: int, b: int) -> int to app.py returning a*b; add test_multiply in test_app.py covering 2*3 and 0*5. (1 rounds): Files already exist and need to be read first
- run 1, T2 Add subtract(a: int, b: int) -> int to app.py returning a-b; add test_subtract in test_app.py covering 5-3 and 10-0. (0 rounds): not reached
- run 1, T3 Add divide(a: int, b: int) -> int to app.py returning a/b; add test_divide in test_app.py covering 10/2 and 5/0. (0 rounds): not reached

Traces (send these with the report):

- run 1: `/home/runner/work/guild/guild/bench/run-1/.codeguild/runs/20261222-085059-f6b203/trace.jsonl`
