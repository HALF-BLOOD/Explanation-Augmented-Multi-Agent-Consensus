# runs/v3

updated 2026-12-02 06:50 UTC, +118 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 86/300 | 86/300 | 85/300 | 85/300 | 85/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 86/300 (99%) | 86/300 (79%) | 86/300 (83%) | 85/300 (98%) | 85/300 (84%) |
| cot:qwen27b | 86/300 (99%) | 86/300 (70%) | 86/300 (79%) | 85/300 (95%) | 85/300 (86%) |
| cot:gemini-flash-lite | 86/300 (97%) | 86/300 (83%) | 86/300 (77%) | 85/300 (99%) | 85/300 (84%) |
| excre | 86/300 (98%) | 86/300 (81%) | 86/300 (87%) | 85/300 (98%) | 85/300 (88%) |
| mad | 86/300 (98%) | 86/300 (80%) | 85/300 (87%) | 85/300 (98%) | 85/300 (87%) |
| sc:gemini-flash-lite | 86/300 (98%) | 86/300 (84%) | 85/300 (76%) | 85/300 (99%) | 85/300 (82%) |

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
