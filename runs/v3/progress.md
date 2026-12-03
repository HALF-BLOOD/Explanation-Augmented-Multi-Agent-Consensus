# runs/v3

updated 2026-12-03 06:53 UTC, +103 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 94/300 | 94/300 | 94/300 | 94/300 | 94/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 94/300 (99%) | 94/300 (81%) | 94/300 (81%) | 94/300 (98%) | 94/300 (81%) |
| cot:qwen27b | 94/300 (99%) | 94/300 (70%) | 94/300 (78%) | 94/300 (95%) | 94/300 (82%) |
| cot:gemini-flash-lite | 94/300 (96%) | 94/300 (81%) | 94/300 (78%) | 94/300 (99%) | 94/300 (80%) |
| excre | 94/300 (98%) | 94/300 (81%) | 94/300 (87%) | 94/300 (98%) | 94/300 (87%) |
| mad | 94/300 (98%) | 94/300 (81%) | 94/300 (86%) | 94/300 (98%) | 94/300 (86%) |
| sc:gemini-flash-lite | 94/300 (97%) | 94/300 (82%) | 94/300 (78%) | 94/300 (99%) | 94/300 (80%) |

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
