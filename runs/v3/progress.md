# runs/v3

updated 2026-11-30 07:51 UTC, +112 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 68/300 | 67/300 | 67/300 | 67/300 | 67/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 68/300 (99%) | 68/300 (78%) | 67/300 (84%) | 67/300 (97%) | 67/300 (84%) |
| cot:qwen27b | 68/300 (99%) | 68/300 (72%) | 67/300 (81%) | 67/300 (94%) | 67/300 (84%) |
| cot:gemini-flash-lite | 68/300 (96%) | 68/300 (82%) | 67/300 (76%) | 67/300 (99%) | 67/300 (82%) |
| excre | 68/300 (97%) | 68/300 (82%) | 67/300 (88%) | 67/300 (97%) | 67/300 (87%) |
| mad | 68/300 (97%) | 68/300 (82%) | 67/300 (88%) | 67/300 (97%) | 67/300 (85%) |
| sc:gemini-flash-lite | 68/300 (97%) | 67/300 (84%) | 67/300 (76%) | 67/300 (99%) | 67/300 (82%) |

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
