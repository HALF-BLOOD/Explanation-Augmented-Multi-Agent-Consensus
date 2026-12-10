# runs/v3

updated 2026-12-10 07:53 UTC, +573 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 220/300 | 220/300 | 220/300 | 219/300 | 219/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 220/300 (98%) | 220/300 (81%) | 220/300 (80%) | 220/300 (97%) | 219/300 (86%) |
| cot:qwen27b | 220/300 (98%) | 220/300 (74%) | 220/300 (78%) | 220/300 (96%) | 219/300 (84%) |
| cot:gemini-flash-lite | 220/300 (95%) | 220/300 (83%) | 220/300 (80%) | 220/300 (97%) | 219/300 (87%) |
| excre | 220/300 (98%) | 220/300 (83%) | 220/300 (84%) | 220/300 (98%) | 219/300 (92%) |
| mad | 220/300 (97%) | 220/300 (85%) | 220/300 (84%) | 220/300 (98%) | 219/300 (92%) |
| sc:gemini-flash-lite | 220/300 (96%) | 220/300 (85%) | 220/300 (82%) | 219/300 (98%) | 219/300 (87%) |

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
