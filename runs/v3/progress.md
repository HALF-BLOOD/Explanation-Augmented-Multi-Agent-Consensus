# runs/v3

updated 2026-12-11 08:00 UTC, +713 this session, stopped: question 249 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 248/300 | 248/300 | 248/300 | 248/300 | 248/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 249/300 (97%) | 248/300 (80%) | 248/300 (79%) | 248/300 (97%) | 248/300 (87%) |
| cot:qwen27b | 249/300 (97%) | 249/300 (74%) | 249/300 (78%) | 249/300 (96%) | 249/300 (84%) |
| cot:gemini-flash-lite | 249/300 (95%) | 249/300 (82%) | 249/300 (81%) | 249/300 (97%) | 249/300 (89%) |
| excre | 248/300 (98%) | 248/300 (82%) | 248/300 (83%) | 248/300 (98%) | 248/300 (92%) |
| mad | 248/300 (97%) | 248/300 (84%) | 248/300 (84%) | 248/300 (98%) | 248/300 (93%) |
| sc:gemini-flash-lite | 249/300 (96%) | 249/300 (84%) | 249/300 (82%) | 249/300 (98%) | 249/300 (89%) |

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
