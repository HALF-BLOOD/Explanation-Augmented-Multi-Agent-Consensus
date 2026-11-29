# runs/v3

updated 2026-11-29 07:13 UTC, +99 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 58/300 | 58/300 | 58/300 | 58/300 | 58/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 59/300 (98%) | 58/300 (79%) | 58/300 (83%) | 58/300 (98%) | 58/300 (84%) |
| cot:qwen27b | 59/300 (98%) | 58/300 (72%) | 58/300 (79%) | 58/300 (95%) | 58/300 (88%) |
| cot:gemini-flash-lite | 59/300 (95%) | 58/300 (81%) | 58/300 (76%) | 58/300 (100%) | 58/300 (83%) |
| excre | 59/300 (97%) | 58/300 (81%) | 58/300 (88%) | 58/300 (98%) | 58/300 (90%) |
| mad | 59/300 (97%) | 58/300 (83%) | 58/300 (88%) | 58/300 (98%) | 58/300 (88%) |
| sc:gemini-flash-lite | 58/300 (97%) | 58/300 (83%) | 58/300 (76%) | 58/300 (98%) | 58/300 (84%) |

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
