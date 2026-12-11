# runs/v3

updated 2026-12-11 07:49 UTC, +644 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 247/300 | 246/300 | 246/300 | 246/300 | 246/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 247/300 (98%) | 247/300 (80%) | 246/300 (79%) | 246/300 (97%) | 246/300 (87%) |
| cot:qwen27b | 247/300 (98%) | 246/300 (74%) | 246/300 (78%) | 246/300 (97%) | 246/300 (84%) |
| cot:gemini-flash-lite | 247/300 (95%) | 246/300 (83%) | 246/300 (81%) | 246/300 (98%) | 246/300 (89%) |
| excre | 247/300 (98%) | 246/300 (82%) | 246/300 (84%) | 246/300 (98%) | 246/300 (92%) |
| mad | 247/300 (97%) | 246/300 (84%) | 246/300 (85%) | 246/300 (98%) | 246/300 (93%) |
| sc:gemini-flash-lite | 247/300 (96%) | 246/300 (84%) | 246/300 (83%) | 246/300 (98%) | 246/300 (89%) |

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
