# runs/v3

updated 2026-12-03 07:23 UTC, +221 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 98/300 | 98/300 | 98/300 | 98/300 | 97/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 98/300 (99%) | 98/300 (82%) | 98/300 (82%) | 98/300 (98%) | 98/300 (81%) |
| cot:qwen27b | 98/300 (99%) | 98/300 (70%) | 98/300 (79%) | 98/300 (95%) | 98/300 (82%) |
| cot:gemini-flash-lite | 98/300 (96%) | 98/300 (81%) | 98/300 (79%) | 98/300 (99%) | 98/300 (80%) |
| excre | 98/300 (98%) | 98/300 (81%) | 98/300 (88%) | 98/300 (98%) | 98/300 (88%) |
| mad | 98/300 (98%) | 98/300 (82%) | 98/300 (87%) | 98/300 (98%) | 97/300 (86%) |
| sc:gemini-flash-lite | 98/300 (97%) | 98/300 (82%) | 98/300 (79%) | 98/300 (99%) | 97/300 (80%) |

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
