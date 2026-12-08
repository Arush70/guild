Model: `qwen2.5-coder:3b` · run 19 · 2026-12-08 13:14 UTC

# codeguild bench: 0/1 runs passed

Profile `ci`: frontier = ollama/qwen2.5-coder:3b, coder = ollama/qwen2.5-coder:3b, reasoner = ollama/qwen2.5-coder:3b, cheap = ollama/qwen2.5-coder:3b

| run | result | tasks accepted | tests after merge | hidden checks | time | calls | tokens in/out | cost |
|---|---|---|---|---|---|---|---|---|
| 1 | FAIL | 1/3 | pass | 2/5 | 3.7 min | 16 | 23,828/2,056 | $0.0000 |

## What went wrong

- run 1, T2 Add multiply function (1 rounds): engineer produced no file changes after two attempts (model wrote code as text)
- run 1, T3 Add divide function (0 rounds): not reached

Traces (send these with the report):

- run 1: `/home/runner/work/guild/guild/bench/run-1/.codeguild/runs/20261208-131050-2ebb67/trace.jsonl`
