# runs/v3

updated 2026-11-30 08:33 UTC, +279 this session, stopped: question 73 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 73/300 | 73/300 | 73/300 | 73/300 | 72/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 73/300 (99%) | 73/300 (79%) | 73/300 (84%) | 73/300 (97%) | 73/300 (85%) |
| cot:qwen27b | 73/300 (99%) | 73/300 (71%) | 73/300 (81%) | 73/300 (95%) | 73/300 (85%) |
| cot:gemini-flash-lite | 73/300 (96%) | 73/300 (82%) | 73/300 (77%) | 73/300 (99%) | 73/300 (84%) |
| excre | 73/300 (97%) | 73/300 (84%) | 73/300 (88%) | 73/300 (97%) | 72/300 (88%) |
| mad | 73/300 (97%) | 73/300 (81%) | 73/300 (88%) | 73/300 (97%) | 72/300 (86%) |
| sc:gemini-flash-lite | 73/300 (97%) | 73/300 (85%) | 73/300 (77%) | 73/300 (99%) | 73/300 (82%) |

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
