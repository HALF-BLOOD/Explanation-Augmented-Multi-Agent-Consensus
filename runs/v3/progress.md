# runs/v3

updated 2026-12-07 10:47 UTC, +504 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 150/300 | 149/300 | 149/300 | 149/300 | 149/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 150/300 (97%) | 150/300 (83%) | 149/300 (80%) | 149/300 (97%) | 149/300 (84%) |
| cot:qwen27b | 150/300 (99%) | 150/300 (71%) | 149/300 (77%) | 149/300 (95%) | 149/300 (84%) |
| cot:gemini-flash-lite | 150/300 (95%) | 150/300 (81%) | 149/300 (79%) | 149/300 (98%) | 149/300 (85%) |
| excre | 150/300 (97%) | 150/300 (81%) | 149/300 (86%) | 149/300 (98%) | 149/300 (91%) |
| mad | 150/300 (97%) | 149/300 (83%) | 149/300 (85%) | 149/300 (97%) | 149/300 (90%) |
| sc:gemini-flash-lite | 150/300 (97%) | 149/300 (83%) | 149/300 (80%) | 149/300 (99%) | 149/300 (85%) |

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
