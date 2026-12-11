# runs/v3

updated 2026-12-11 07:18 UTC, +419 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 239/300 | 239/300 | 239/300 | 238/300 | 238/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 239/300 (98%) | 239/300 (81%) | 239/300 (79%) | 239/300 (97%) | 238/300 (86%) |
| cot:qwen27b | 239/300 (98%) | 239/300 (74%) | 239/300 (79%) | 239/300 (97%) | 238/300 (84%) |
| cot:gemini-flash-lite | 239/300 (95%) | 239/300 (83%) | 239/300 (81%) | 239/300 (97%) | 238/300 (88%) |
| excre | 239/300 (98%) | 239/300 (83%) | 239/300 (84%) | 239/300 (98%) | 238/300 (92%) |
| mad | 239/300 (97%) | 239/300 (85%) | 239/300 (84%) | 238/300 (98%) | 238/300 (92%) |
| sc:gemini-flash-lite | 239/300 (97%) | 239/300 (85%) | 239/300 (82%) | 238/300 (98%) | 238/300 (88%) |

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
