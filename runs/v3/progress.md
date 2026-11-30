# runs/v3

updated 2026-11-30 08:22 UTC, +232 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 72/300 | 71/300 | 71/300 | 71/300 | 71/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 72/300 (99%) | 72/300 (79%) | 71/300 (85%) | 71/300 (97%) | 71/300 (85%) |
| cot:qwen27b | 72/300 (99%) | 72/300 (71%) | 71/300 (82%) | 71/300 (94%) | 71/300 (85%) |
| cot:gemini-flash-lite | 72/300 (96%) | 72/300 (82%) | 71/300 (77%) | 71/300 (99%) | 71/300 (83%) |
| excre | 72/300 (97%) | 72/300 (83%) | 71/300 (89%) | 71/300 (97%) | 71/300 (87%) |
| mad | 72/300 (97%) | 72/300 (81%) | 71/300 (89%) | 71/300 (97%) | 71/300 (86%) |
| sc:gemini-flash-lite | 72/300 (97%) | 71/300 (85%) | 71/300 (77%) | 71/300 (99%) | 71/300 (82%) |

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
