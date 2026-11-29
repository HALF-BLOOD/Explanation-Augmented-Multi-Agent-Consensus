# runs/v3

updated 2026-11-29 08:00 UTC, +263 this session, stopped: question 64 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 64/300 | 63/300 | 63/300 | 63/300 | 63/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 64/300 (98%) | 64/300 (78%) | 63/300 (84%) | 63/300 (97%) | 63/300 (86%) |
| cot:qwen27b | 64/300 (98%) | 64/300 (72%) | 64/300 (81%) | 64/300 (94%) | 64/300 (88%) |
| cot:gemini-flash-lite | 64/300 (95%) | 64/300 (81%) | 64/300 (77%) | 64/300 (98%) | 64/300 (83%) |
| excre | 64/300 (97%) | 63/300 (81%) | 63/300 (89%) | 63/300 (97%) | 63/300 (89%) |
| mad | 64/300 (97%) | 63/300 (81%) | 63/300 (89%) | 63/300 (97%) | 63/300 (87%) |
| sc:gemini-flash-lite | 64/300 (97%) | 64/300 (83%) | 64/300 (77%) | 64/300 (98%) | 64/300 (84%) |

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
