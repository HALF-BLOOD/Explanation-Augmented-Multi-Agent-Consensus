# runs/v3

updated 2026-12-14 07:40 UTC, +722 this session, stopped: question 298 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 298/300 | 298/300 | 297/300 | 297/300 | 297/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 298/300 (96%) | 298/300 (82%) | 298/300 (79%) | 297/300 (97%) | 297/300 (85%) |
| cot:qwen27b | 298/300 (97%) | 298/300 (77%) | 298/300 (78%) | 298/300 (96%) | 298/300 (85%) |
| cot:gemini-flash-lite | 298/300 (95%) | 298/300 (84%) | 298/300 (79%) | 298/300 (97%) | 298/300 (89%) |
| excre | 298/300 (97%) | 298/300 (82%) | 297/300 (83%) | 297/300 (97%) | 297/300 (93%) |
| mad | 298/300 (97%) | 298/300 (85%) | 297/300 (83%) | 297/300 (97%) | 297/300 (93%) |
| sc:gemini-flash-lite | 298/300 (96%) | 298/300 (85%) | 298/300 (80%) | 298/300 (98%) | 298/300 (89%) |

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
