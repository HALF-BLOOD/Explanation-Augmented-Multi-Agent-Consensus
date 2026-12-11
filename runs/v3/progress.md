# runs/v3

updated 2026-12-11 06:48 UTC, +217 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 232/300 | 232/300 | 232/300 | 232/300 | 232/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 232/300 (98%) | 232/300 (81%) | 232/300 (79%) | 232/300 (97%) | 232/300 (86%) |
| cot:qwen27b | 232/300 (98%) | 232/300 (74%) | 232/300 (78%) | 232/300 (97%) | 232/300 (84%) |
| cot:gemini-flash-lite | 232/300 (95%) | 232/300 (83%) | 232/300 (81%) | 232/300 (97%) | 232/300 (88%) |
| excre | 232/300 (98%) | 232/300 (83%) | 232/300 (84%) | 232/300 (98%) | 232/300 (92%) |
| mad | 232/300 (97%) | 232/300 (84%) | 232/300 (84%) | 232/300 (98%) | 232/300 (92%) |
| sc:gemini-flash-lite | 232/300 (97%) | 232/300 (84%) | 232/300 (82%) | 232/300 (98%) | 232/300 (88%) |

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
