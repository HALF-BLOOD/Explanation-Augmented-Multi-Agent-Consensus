# runs/v3

updated 2026-12-14 07:31 UTC, +662 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 296/300 | 296/300 | 296/300 | 295/300 | 295/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 296/300 (96%) | 296/300 (81%) | 296/300 (79%) | 296/300 (97%) | 295/300 (84%) |
| cot:qwen27b | 296/300 (97%) | 296/300 (77%) | 296/300 (78%) | 296/300 (96%) | 295/300 (85%) |
| cot:gemini-flash-lite | 296/300 (95%) | 296/300 (83%) | 296/300 (79%) | 296/300 (97%) | 295/300 (88%) |
| excre | 296/300 (97%) | 296/300 (82%) | 296/300 (83%) | 296/300 (97%) | 295/300 (93%) |
| mad | 296/300 (97%) | 296/300 (84%) | 296/300 (83%) | 295/300 (97%) | 295/300 (93%) |
| sc:gemini-flash-lite | 296/300 (96%) | 296/300 (85%) | 296/300 (80%) | 295/300 (98%) | 295/300 (89%) |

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
