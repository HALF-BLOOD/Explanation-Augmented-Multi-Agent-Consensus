# runs/v3

updated 2026-12-08 07:47 UTC, +167 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 165/300 | 164/300 | 164/300 | 164/300 | 164/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 165/300 (98%) | 165/300 (84%) | 164/300 (79%) | 164/300 (97%) | 164/300 (85%) |
| cot:qwen27b | 165/300 (99%) | 165/300 (72%) | 164/300 (76%) | 164/300 (96%) | 164/300 (84%) |
| cot:gemini-flash-lite | 165/300 (95%) | 165/300 (81%) | 164/300 (79%) | 164/300 (98%) | 164/300 (85%) |
| excre | 165/300 (98%) | 165/300 (82%) | 164/300 (85%) | 164/300 (98%) | 164/300 (92%) |
| mad | 165/300 (97%) | 164/300 (84%) | 164/300 (84%) | 164/300 (98%) | 164/300 (90%) |
| sc:gemini-flash-lite | 165/300 (97%) | 164/300 (84%) | 164/300 (79%) | 164/300 (99%) | 164/300 (85%) |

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
