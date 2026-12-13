# runs/v3

updated 2026-12-13 07:44 UTC, +754 this session, stopped: question 274 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 274/300 | 273/300 | 273/300 | 273/300 | 273/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 274/300 (97%) | 274/300 (81%) | 273/300 (79%) | 273/300 (97%) | 273/300 (85%) |
| cot:qwen27b | 274/300 (97%) | 274/300 (76%) | 274/300 (78%) | 274/300 (96%) | 274/300 (84%) |
| cot:gemini-flash-lite | 274/300 (96%) | 274/300 (83%) | 274/300 (80%) | 274/300 (97%) | 274/300 (88%) |
| excre | 274/300 (97%) | 274/300 (82%) | 273/300 (84%) | 273/300 (97%) | 273/300 (92%) |
| mad | 274/300 (97%) | 273/300 (84%) | 273/300 (84%) | 273/300 (97%) | 273/300 (93%) |
| sc:gemini-flash-lite | 274/300 (97%) | 274/300 (85%) | 274/300 (81%) | 274/300 (98%) | 274/300 (89%) |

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
