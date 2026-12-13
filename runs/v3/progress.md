# runs/v3

updated 2026-12-13 07:16 UTC, +558 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 267/300 | 267/300 | 267/300 | 267/300 | 267/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 268/300 (97%) | 267/300 (81%) | 267/300 (79%) | 267/300 (97%) | 267/300 (85%) |
| cot:qwen27b | 268/300 (97%) | 267/300 (75%) | 267/300 (79%) | 267/300 (97%) | 267/300 (84%) |
| cot:gemini-flash-lite | 268/300 (96%) | 267/300 (83%) | 267/300 (80%) | 267/300 (97%) | 267/300 (88%) |
| excre | 268/300 (97%) | 267/300 (82%) | 267/300 (84%) | 267/300 (98%) | 267/300 (92%) |
| mad | 267/300 (97%) | 267/300 (84%) | 267/300 (84%) | 267/300 (98%) | 267/300 (93%) |
| sc:gemini-flash-lite | 267/300 (97%) | 267/300 (84%) | 267/300 (81%) | 267/300 (98%) | 267/300 (88%) |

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
