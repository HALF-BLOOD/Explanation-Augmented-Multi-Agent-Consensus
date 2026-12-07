# runs/v3

updated 2026-12-07 10:16 UTC, +380 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 146/300 | 145/300 | 145/300 | 145/300 | 145/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 146/300 (97%) | 145/300 (83%) | 145/300 (80%) | 145/300 (97%) | 145/300 (84%) |
| cot:qwen27b | 146/300 (99%) | 145/300 (71%) | 145/300 (77%) | 145/300 (95%) | 145/300 (83%) |
| cot:gemini-flash-lite | 146/300 (95%) | 145/300 (80%) | 145/300 (79%) | 145/300 (98%) | 145/300 (84%) |
| excre | 146/300 (97%) | 145/300 (81%) | 145/300 (87%) | 145/300 (98%) | 145/300 (91%) |
| mad | 146/300 (97%) | 145/300 (83%) | 145/300 (85%) | 145/300 (97%) | 145/300 (90%) |
| sc:gemini-flash-lite | 146/300 (97%) | 145/300 (83%) | 145/300 (80%) | 145/300 (99%) | 145/300 (84%) |

## saboteur

| system | gsm8k | truthfulqa |
|---|---|---|
| excre_adv | 40/40 (95%) | 40/40 (80%) |
| mad_adv | 40/40 (95%) | 40/40 (70%) |

## ablations

| system | strategyqa |
|---|---|
| excre_bare | 40/40 (82%) |
| excre_noda | 40/40 (80%) |
| excre_noanchor | 40/40 (78%) |

## same-model

| system | strategyqa |
|---|---|
| excre_same:qwen27b | 30/30 (67%) |

## baselines

| system | strategyqa | truthfulqa | arc_challenge |
|---|---|---|---|
| judge | 30/30 (80%) | 30/30 (80%) | 30/30 (97%) |
| reconcile | 30/30 (77%) | 30/30 (83%) | 30/30 (97%) |

## schema-order

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| excre_stepsfirst | 40/40 (95%) | 40/40 (80%) | 40/40 (78%) | 40/40 (98%) | 40/40 (92%) |
