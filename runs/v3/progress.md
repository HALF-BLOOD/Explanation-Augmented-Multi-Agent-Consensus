# runs/v3

updated 2026-12-13 06:46 UTC, +355 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 261/300 | 260/300 | 260/300 | 260/300 | 260/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 261/300 (97%) | 261/300 (80%) | 260/300 (78%) | 260/300 (97%) | 260/300 (86%) |
| cot:qwen27b | 261/300 (97%) | 261/300 (74%) | 260/300 (78%) | 260/300 (97%) | 260/300 (84%) |
| cot:gemini-flash-lite | 261/300 (95%) | 261/300 (82%) | 260/300 (80%) | 260/300 (97%) | 260/300 (88%) |
| excre | 261/300 (97%) | 261/300 (82%) | 260/300 (83%) | 260/300 (98%) | 260/300 (92%) |
| mad | 261/300 (97%) | 261/300 (84%) | 260/300 (84%) | 260/300 (98%) | 260/300 (93%) |
| sc:gemini-flash-lite | 261/300 (97%) | 260/300 (84%) | 260/300 (82%) | 260/300 (98%) | 260/300 (88%) |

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
