# runs/v3

updated 2026-12-09 08:31 UTC, +809 this session, stopped: question 201 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 201/300 | 200/300 | 200/300 | 200/300 | 200/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 201/300 (98%) | 201/300 (82%) | 200/300 (80%) | 200/300 (97%) | 200/300 (85%) |
| cot:qwen27b | 201/300 (98%) | 201/300 (74%) | 201/300 (78%) | 201/300 (97%) | 201/300 (84%) |
| cot:gemini-flash-lite | 201/300 (95%) | 201/300 (83%) | 201/300 (80%) | 201/300 (98%) | 201/300 (87%) |
| excre | 201/300 (98%) | 201/300 (84%) | 200/300 (84%) | 200/300 (98%) | 200/300 (92%) |
| mad | 201/300 (97%) | 200/300 (84%) | 200/300 (84%) | 200/300 (98%) | 200/300 (92%) |
| sc:gemini-flash-lite | 201/300 (96%) | 201/300 (85%) | 201/300 (81%) | 201/300 (99%) | 201/300 (87%) |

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
