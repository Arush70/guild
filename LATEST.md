Model: `qwen2.5-coder:3b` · run 29 · 2026-12-18 08:13 UTC

# codeguild bench: 0/1 runs passed

Profile `ci`: frontier = ollama/qwen2.5-coder:3b, coder = ollama/qwen2.5-coder:3b, reasoner = ollama/qwen2.5-coder:3b, cheap = ollama/qwen2.5-coder:3b

| run | result | tasks accepted | tests after merge | hidden checks | time | calls | tokens in/out | cost |
|---|---|---|---|---|---|---|---|---|
| 1 | FAIL | 0/3 | pass | 1/5 | 2.3 min | 6 | 8,948/1,009 | $0.0000 |

## What went wrong

- run 1, T1 Add multiply function (1 rounds): Failed to implement multiply function
- run 1, T2 Add subtract function (0 rounds): not reached
- run 1, T3 Add divide function (0 rounds): not reached

Traces (send these with the report):

- run 1: `/home/runner/work/guild/guild/bench/run-1/.codeguild/runs/20261218-081046-378965/trace.jsonl`
