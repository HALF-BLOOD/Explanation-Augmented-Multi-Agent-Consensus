# runs/v3

updated 2026-12-10 06:52 UTC, +182 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 207/300 | 207/300 | 207/300 | 206/300 | 206/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 207/300 (98%) | 207/300 (82%) | 207/300 (80%) | 207/300 (97%) | 206/300 (85%) |
| cot:qwen27b | 207/300 (98%) | 207/300 (74%) | 207/300 (78%) | 207/300 (96%) | 206/300 (84%) |
| cot:gemini-flash-lite | 207/300 (95%) | 207/300 (84%) | 207/300 (80%) | 207/300 (97%) | 206/300 (87%) |
| excre | 207/300 (98%) | 207/300 (84%) | 207/300 (85%) | 207/300 (98%) | 206/300 (91%) |
| mad | 207/300 (97%) | 207/300 (85%) | 207/300 (84%) | 206/300 (98%) | 206/300 (92%) |
| sc:gemini-flash-lite | 207/300 (96%) | 207/300 (85%) | 207/300 (81%) | 206/300 (98%) | 206/300 (87%) |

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
