# runs/v3

updated 2026-12-07 09:46 UTC, +193 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 139/300 | 139/300 | 139/300 | 139/300 | 138/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 139/300 (97%) | 139/300 (82%) | 139/300 (81%) | 139/300 (97%) | 139/300 (84%) |
| cot:qwen27b | 139/300 (99%) | 139/300 (71%) | 139/300 (79%) | 139/300 (95%) | 139/300 (83%) |
| cot:gemini-flash-lite | 139/300 (94%) | 139/300 (81%) | 139/300 (79%) | 139/300 (98%) | 139/300 (84%) |
| excre | 139/300 (97%) | 139/300 (82%) | 139/300 (88%) | 139/300 (98%) | 139/300 (91%) |
| mad | 139/300 (96%) | 139/300 (83%) | 139/300 (86%) | 139/300 (97%) | 139/300 (89%) |
| sc:gemini-flash-lite | 139/300 (96%) | 139/300 (83%) | 139/300 (81%) | 139/300 (99%) | 138/300 (85%) |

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
