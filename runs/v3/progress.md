# runs/v3

updated 2026-12-09 07:01 UTC, +319 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 185/300 | 184/300 | 184/300 | 184/300 | 184/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 185/300 (97%) | 185/300 (83%) | 184/300 (80%) | 184/300 (97%) | 184/300 (85%) |
| cot:qwen27b | 185/300 (98%) | 185/300 (73%) | 184/300 (77%) | 184/300 (96%) | 184/300 (84%) |
| cot:gemini-flash-lite | 185/300 (95%) | 185/300 (82%) | 184/300 (79%) | 184/300 (97%) | 184/300 (86%) |
| excre | 185/300 (97%) | 185/300 (83%) | 184/300 (85%) | 184/300 (98%) | 184/300 (92%) |
| mad | 185/300 (97%) | 184/300 (84%) | 184/300 (83%) | 184/300 (98%) | 184/300 (91%) |
| sc:gemini-flash-lite | 185/300 (96%) | 184/300 (84%) | 184/300 (80%) | 184/300 (98%) | 184/300 (87%) |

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
