# runs/v3

updated 2026-12-08 08:18 UTC, +293 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 169/300 | 169/300 | 168/300 | 168/300 | 168/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 169/300 (98%) | 169/300 (84%) | 169/300 (79%) | 168/300 (97%) | 168/300 (85%) |
| cot:qwen27b | 169/300 (99%) | 169/300 (73%) | 169/300 (76%) | 168/300 (96%) | 168/300 (85%) |
| cot:gemini-flash-lite | 169/300 (95%) | 169/300 (82%) | 169/300 (79%) | 168/300 (98%) | 168/300 (85%) |
| excre | 169/300 (98%) | 169/300 (83%) | 169/300 (85%) | 168/300 (98%) | 168/300 (92%) |
| mad | 169/300 (97%) | 169/300 (84%) | 168/300 (83%) | 168/300 (98%) | 168/300 (90%) |
| sc:gemini-flash-lite | 169/300 (96%) | 169/300 (84%) | 168/300 (80%) | 168/300 (98%) | 168/300 (86%) |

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
