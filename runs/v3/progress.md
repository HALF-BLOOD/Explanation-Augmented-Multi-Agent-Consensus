# runs/v3

updated 2026-12-10 07:23 UTC, +386 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 214/300 | 214/300 | 213/300 | 213/300 | 213/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 214/300 (98%) | 214/300 (82%) | 214/300 (80%) | 213/300 (97%) | 213/300 (85%) |
| cot:qwen27b | 214/300 (98%) | 214/300 (75%) | 214/300 (79%) | 213/300 (96%) | 213/300 (85%) |
| cot:gemini-flash-lite | 214/300 (95%) | 214/300 (84%) | 214/300 (80%) | 213/300 (97%) | 213/300 (87%) |
| excre | 214/300 (98%) | 214/300 (84%) | 214/300 (85%) | 213/300 (98%) | 213/300 (92%) |
| mad | 214/300 (97%) | 214/300 (85%) | 213/300 (85%) | 213/300 (98%) | 213/300 (92%) |
| sc:gemini-flash-lite | 214/300 (96%) | 214/300 (85%) | 213/300 (82%) | 213/300 (98%) | 213/300 (87%) |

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
