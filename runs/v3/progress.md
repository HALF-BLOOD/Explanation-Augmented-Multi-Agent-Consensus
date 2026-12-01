# runs/v3

updated 2026-12-01 07:40 UTC, +260 this session, stopped: question 82 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 82/300 | 81/300 | 81/300 | 81/300 | 81/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 82/300 (99%) | 81/300 (79%) | 81/300 (83%) | 81/300 (98%) | 81/300 (83%) |
| cot:qwen27b | 82/300 (99%) | 82/300 (71%) | 82/300 (79%) | 82/300 (95%) | 82/300 (85%) |
| cot:gemini-flash-lite | 82/300 (96%) | 82/300 (83%) | 82/300 (77%) | 82/300 (99%) | 82/300 (83%) |
| excre | 82/300 (98%) | 81/300 (83%) | 81/300 (88%) | 81/300 (98%) | 81/300 (88%) |
| mad | 82/300 (98%) | 81/300 (80%) | 81/300 (88%) | 81/300 (98%) | 81/300 (86%) |
| sc:gemini-flash-lite | 82/300 (98%) | 82/300 (84%) | 82/300 (77%) | 82/300 (99%) | 82/300 (82%) |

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
