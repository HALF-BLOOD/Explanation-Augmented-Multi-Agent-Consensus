# runs/v3

updated 2026-12-07 11:17 UTC, +667 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 155/300 | 155/300 | 155/300 | 154/300 | 154/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 155/300 (97%) | 155/300 (83%) | 155/300 (81%) | 155/300 (97%) | 154/300 (84%) |
| cot:qwen27b | 155/300 (99%) | 155/300 (71%) | 155/300 (77%) | 155/300 (95%) | 154/300 (84%) |
| cot:gemini-flash-lite | 155/300 (95%) | 155/300 (81%) | 155/300 (78%) | 155/300 (98%) | 154/300 (84%) |
| excre | 155/300 (97%) | 155/300 (81%) | 155/300 (85%) | 155/300 (98%) | 154/300 (92%) |
| mad | 155/300 (97%) | 155/300 (83%) | 155/300 (85%) | 155/300 (97%) | 154/300 (90%) |
| sc:gemini-flash-lite | 155/300 (97%) | 155/300 (84%) | 155/300 (79%) | 154/300 (99%) | 154/300 (84%) |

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
