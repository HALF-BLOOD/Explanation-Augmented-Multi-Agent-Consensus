# runs/v3

updated 2026-12-01 06:56 UTC, +97 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 76/300 | 76/300 | 76/300 | 76/300 | 76/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 77/300 (99%) | 76/300 (79%) | 76/300 (82%) | 76/300 (97%) | 76/300 (83%) |
| cot:qwen27b | 77/300 (99%) | 76/300 (71%) | 76/300 (79%) | 76/300 (95%) | 76/300 (84%) |
| cot:gemini-flash-lite | 77/300 (96%) | 76/300 (82%) | 76/300 (76%) | 76/300 (99%) | 76/300 (82%) |
| excre | 77/300 (97%) | 76/300 (83%) | 76/300 (87%) | 76/300 (97%) | 76/300 (87%) |
| mad | 77/300 (97%) | 76/300 (80%) | 76/300 (87%) | 76/300 (97%) | 76/300 (86%) |
| sc:gemini-flash-lite | 76/300 (97%) | 76/300 (84%) | 76/300 (76%) | 76/300 (99%) | 76/300 (80%) |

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
