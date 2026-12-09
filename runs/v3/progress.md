# runs/v3

updated 2026-12-09 06:30 UTC, +169 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 180/300 | 179/300 | 179/300 | 179/300 | 179/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 180/300 (97%) | 180/300 (84%) | 179/300 (80%) | 179/300 (97%) | 179/300 (85%) |
| cot:qwen27b | 180/300 (98%) | 180/300 (73%) | 179/300 (77%) | 179/300 (96%) | 179/300 (84%) |
| cot:gemini-flash-lite | 180/300 (94%) | 180/300 (82%) | 179/300 (79%) | 179/300 (98%) | 179/300 (85%) |
| excre | 180/300 (97%) | 180/300 (83%) | 179/300 (85%) | 179/300 (98%) | 179/300 (92%) |
| mad | 180/300 (97%) | 179/300 (84%) | 179/300 (83%) | 179/300 (98%) | 179/300 (91%) |
| sc:gemini-flash-lite | 180/300 (96%) | 179/300 (84%) | 179/300 (80%) | 179/300 (98%) | 179/300 (87%) |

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
