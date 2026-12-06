# runs/v3

updated 2026-12-06 07:10 UTC, +434 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 124/300 | 124/300 | 123/300 | 123/300 | 123/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 124/300 (98%) | 124/300 (80%) | 123/300 (82%) | 123/300 (98%) | 123/300 (83%) |
| cot:qwen27b | 124/300 (98%) | 124/300 (69%) | 123/300 (80%) | 123/300 (95%) | 123/300 (84%) |
| cot:gemini-flash-lite | 124/300 (95%) | 124/300 (80%) | 123/300 (80%) | 123/300 (98%) | 123/300 (84%) |
| excre | 124/300 (98%) | 124/300 (81%) | 123/300 (89%) | 123/300 (98%) | 123/300 (90%) |
| mad | 124/300 (98%) | 124/300 (81%) | 123/300 (88%) | 123/300 (98%) | 123/300 (89%) |
| sc:gemini-flash-lite | 124/300 (97%) | 124/300 (82%) | 123/300 (80%) | 123/300 (99%) | 123/300 (85%) |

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
