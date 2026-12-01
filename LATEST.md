Model: `qwen2.5-coder:3b` · run 13 · 2026-12-01 19:14 UTC

# codeguild bench: 0/1 runs passed

Profile `ci`: frontier = ollama/qwen2.5-coder:3b, coder = ollama/qwen2.5-coder:3b, reasoner = ollama/qwen2.5-coder:3b, cheap = ollama/qwen2.5-coder:3b

| run | result | tasks accepted | tests after merge | hidden checks | time | calls | tokens in/out | cost |
|---|---|---|---|---|---|---|---|---|
| 1 | FAIL | 0/3 | pass | 1/5 | 2.6 min | 7 | 10,820/1,198 | $0.0000 |

## What went wrong

- run 1, T1 Add multiply(a: int, b: int) -> int to app.py returning a*b (1 rounds): engineer produced no file changes (after push-back)
- run 1, T2 Add subtract(a: int, b: int) -> int to app.py returning a-b (0 rounds): not reached
- run 1, T3 Add divide(a: int, b: int) -> int to app.py returning a/b (0 rounds): not reached

Traces (send these with the report):

- run 1: `/home/runner/work/guild/guild/bench/run-1/.codeguild/runs/20261201-191153-df1fa7/trace.jsonl`
