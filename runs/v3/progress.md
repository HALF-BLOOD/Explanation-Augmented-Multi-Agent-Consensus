# runs/v3

updated 2026-12-09 07:31 UTC, +439 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 189/300 | 188/300 | 188/300 | 188/300 | 188/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 189/300 (97%) | 189/300 (83%) | 188/300 (80%) | 188/300 (97%) | 188/300 (86%) |
| cot:qwen27b | 189/300 (98%) | 189/300 (74%) | 188/300 (77%) | 188/300 (96%) | 188/300 (84%) |
| cot:gemini-flash-lite | 189/300 (95%) | 189/300 (83%) | 188/300 (80%) | 188/300 (97%) | 188/300 (86%) |
| excre | 189/300 (97%) | 189/300 (84%) | 188/300 (85%) | 188/300 (98%) | 188/300 (92%) |
| mad | 189/300 (97%) | 188/300 (85%) | 188/300 (84%) | 188/300 (98%) | 188/300 (91%) |
| sc:gemini-flash-lite | 189/300 (96%) | 188/300 (85%) | 188/300 (80%) | 188/300 (98%) | 188/300 (87%) |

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
