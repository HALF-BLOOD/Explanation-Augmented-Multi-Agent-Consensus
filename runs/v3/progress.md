# runs/v3

updated 2026-12-15 06:14 UTC, +68 this session, stopped: plan finished

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 300/300 | 300/300 | 300/300 | 300/300 | 300/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 300/300 (96%) | 300/300 (82%) | 300/300 (78%) | 300/300 (97%) | 300/300 (85%) |
| cot:qwen27b | 300/300 (97%) | 300/300 (77%) | 300/300 (78%) | 300/300 (96%) | 300/300 (85%) |
| cot:gemini-flash-lite | 300/300 (95%) | 300/300 (84%) | 300/300 (79%) | 300/300 (97%) | 300/300 (89%) |
| excre | 300/300 (97%) | 300/300 (82%) | 300/300 (83%) | 300/300 (97%) | 300/300 (93%) |
| mad | 300/300 (97%) | 300/300 (85%) | 300/300 (83%) | 300/300 (97%) | 300/300 (93%) |
| sc:gemini-flash-lite | 300/300 (96%) | 300/300 (85%) | 300/300 (80%) | 300/300 (98%) | 300/300 (89%) |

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
