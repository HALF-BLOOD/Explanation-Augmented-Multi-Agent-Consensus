# runs/v3

updated 2026-12-06 07:50 UTC, +708 this session, stopped: question 133 waiting on gemini-flash-lite  
gemini-flash-lite benched: daily quota used up

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 133/300 | 132/300 | 132/300 | 132/300 | 132/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 133/300 (97%) | 133/300 (81%) | 133/300 (81%) | 133/300 (97%) | 133/300 (84%) |
| cot:qwen27b | 133/300 (98%) | 133/300 (71%) | 133/300 (79%) | 133/300 (95%) | 133/300 (84%) |
| cot:gemini-flash-lite | 133/300 (95%) | 133/300 (81%) | 132/300 (80%) | 132/300 (98%) | 132/300 (85%) |
| excre | 133/300 (97%) | 133/300 (82%) | 132/300 (88%) | 132/300 (98%) | 132/300 (91%) |
| mad | 133/300 (96%) | 132/300 (82%) | 132/300 (87%) | 132/300 (97%) | 132/300 (89%) |
| sc:gemini-flash-lite | 133/300 (97%) | 132/300 (83%) | 132/300 (81%) | 132/300 (98%) | 132/300 (86%) |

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
