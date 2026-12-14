# runs/v3

updated 2026-12-14 07:01 UTC, +441 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 289/300 | 288/300 | 288/300 | 288/300 | 288/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 289/300 (96%) | 289/300 (81%) | 288/300 (79%) | 288/300 (97%) | 288/300 (84%) |
| cot:qwen27b | 289/300 (97%) | 289/300 (76%) | 288/300 (78%) | 288/300 (96%) | 288/300 (84%) |
| cot:gemini-flash-lite | 289/300 (96%) | 289/300 (83%) | 288/300 (80%) | 288/300 (97%) | 288/300 (88%) |
| excre | 289/300 (97%) | 289/300 (82%) | 288/300 (83%) | 288/300 (97%) | 288/300 (92%) |
| mad | 289/300 (97%) | 289/300 (84%) | 288/300 (84%) | 288/300 (97%) | 288/300 (93%) |
| sc:gemini-flash-lite | 289/300 (97%) | 288/300 (85%) | 288/300 (81%) | 288/300 (98%) | 288/300 (89%) |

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
