# runs/v3

updated 2026-12-02 07:20 UTC, +214 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 89/300 | 89/300 | 89/300 | 88/300 | 88/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 89/300 (99%) | 89/300 (80%) | 89/300 (82%) | 89/300 (98%) | 88/300 (82%) |
| cot:qwen27b | 89/300 (99%) | 89/300 (70%) | 89/300 (79%) | 89/300 (94%) | 88/300 (84%) |
| cot:gemini-flash-lite | 89/300 (97%) | 89/300 (82%) | 89/300 (78%) | 89/300 (99%) | 88/300 (83%) |
| excre | 89/300 (98%) | 89/300 (81%) | 89/300 (87%) | 89/300 (98%) | 88/300 (89%) |
| mad | 89/300 (98%) | 89/300 (80%) | 89/300 (87%) | 88/300 (98%) | 88/300 (88%) |
| sc:gemini-flash-lite | 89/300 (98%) | 89/300 (83%) | 89/300 (78%) | 88/300 (99%) | 88/300 (82%) |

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
