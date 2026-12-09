# runs/v3

updated 2026-12-09 08:02 UTC, +613 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 194/300 | 194/300 | 194/300 | 194/300 | 194/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 195/300 (97%) | 194/300 (82%) | 194/300 (80%) | 194/300 (97%) | 194/300 (86%) |
| cot:qwen27b | 195/300 (98%) | 194/300 (73%) | 194/300 (78%) | 194/300 (96%) | 194/300 (84%) |
| cot:gemini-flash-lite | 195/300 (95%) | 194/300 (82%) | 194/300 (80%) | 194/300 (97%) | 194/300 (87%) |
| excre | 195/300 (97%) | 194/300 (83%) | 194/300 (85%) | 194/300 (98%) | 194/300 (92%) |
| mad | 194/300 (97%) | 194/300 (84%) | 194/300 (84%) | 194/300 (98%) | 194/300 (92%) |
| sc:gemini-flash-lite | 194/300 (96%) | 194/300 (84%) | 194/300 (81%) | 194/300 (98%) | 194/300 (88%) |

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
