# runs/v3

updated 2026-12-14 06:30 UTC, +212 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 281/300 | 281/300 | 281/300 | 280/300 | 280/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 281/300 (96%) | 281/300 (81%) | 281/300 (79%) | 281/300 (97%) | 280/300 (85%) |
| cot:qwen27b | 281/300 (97%) | 281/300 (76%) | 281/300 (79%) | 281/300 (96%) | 280/300 (84%) |
| cot:gemini-flash-lite | 281/300 (95%) | 281/300 (83%) | 281/300 (80%) | 281/300 (97%) | 280/300 (89%) |
| excre | 281/300 (97%) | 281/300 (82%) | 281/300 (84%) | 281/300 (97%) | 280/300 (92%) |
| mad | 281/300 (97%) | 281/300 (84%) | 281/300 (84%) | 280/300 (98%) | 280/300 (93%) |
| sc:gemini-flash-lite | 281/300 (96%) | 281/300 (85%) | 281/300 (81%) | 280/300 (98%) | 280/300 (89%) |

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
