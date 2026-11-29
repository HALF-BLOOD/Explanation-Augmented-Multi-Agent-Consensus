# runs/v3

updated 2026-11-29 07:44 UTC, +201 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 62/300 | 62/300 | 61/300 | 61/300 | 61/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 62/300 (98%) | 62/300 (79%) | 62/300 (84%) | 61/300 (98%) | 61/300 (85%) |
| cot:qwen27b | 62/300 (98%) | 62/300 (73%) | 62/300 (81%) | 61/300 (95%) | 61/300 (87%) |
| cot:gemini-flash-lite | 62/300 (95%) | 62/300 (82%) | 62/300 (76%) | 61/300 (100%) | 61/300 (82%) |
| excre | 62/300 (97%) | 62/300 (81%) | 62/300 (89%) | 61/300 (98%) | 61/300 (89%) |
| mad | 62/300 (97%) | 62/300 (82%) | 62/300 (89%) | 61/300 (98%) | 61/300 (87%) |
| sc:gemini-flash-lite | 62/300 (97%) | 62/300 (84%) | 61/300 (75%) | 61/300 (98%) | 61/300 (84%) |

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
