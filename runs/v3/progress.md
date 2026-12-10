# runs/v3

updated 2026-12-10 08:17 UTC, +723 this session, stopped: question 225 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 225/300 | 225/300 | 224/300 | 224/300 | 224/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 225/300 (98%) | 225/300 (81%) | 225/300 (79%) | 224/300 (97%) | 224/300 (86%) |
| cot:qwen27b | 225/300 (98%) | 225/300 (74%) | 225/300 (78%) | 225/300 (96%) | 225/300 (84%) |
| cot:gemini-flash-lite | 225/300 (95%) | 225/300 (84%) | 225/300 (80%) | 225/300 (97%) | 225/300 (88%) |
| excre | 225/300 (98%) | 225/300 (83%) | 225/300 (84%) | 224/300 (98%) | 224/300 (92%) |
| mad | 225/300 (97%) | 225/300 (85%) | 224/300 (84%) | 224/300 (98%) | 224/300 (92%) |
| sc:gemini-flash-lite | 225/300 (96%) | 225/300 (85%) | 225/300 (82%) | 225/300 (98%) | 225/300 (88%) |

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
