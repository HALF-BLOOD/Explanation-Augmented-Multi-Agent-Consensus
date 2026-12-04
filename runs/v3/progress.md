# runs/v3

updated 2026-12-04 07:45 UTC, +279 this session, stopped: question 109 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 109/300 | 109/300 | 109/300 | 109/300 | 108/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 109/300 (99%) | 109/300 (81%) | 109/300 (82%) | 109/300 (98%) | 109/300 (82%) |
| cot:qwen27b | 109/300 (99%) | 109/300 (69%) | 109/300 (80%) | 109/300 (95%) | 109/300 (83%) |
| cot:gemini-flash-lite | 109/300 (95%) | 109/300 (80%) | 109/300 (79%) | 109/300 (99%) | 109/300 (82%) |
| excre | 109/300 (98%) | 109/300 (81%) | 109/300 (88%) | 109/300 (98%) | 108/300 (89%) |
| mad | 109/300 (98%) | 109/300 (81%) | 109/300 (87%) | 109/300 (98%) | 108/300 (87%) |
| sc:gemini-flash-lite | 109/300 (97%) | 109/300 (82%) | 109/300 (80%) | 109/300 (99%) | 109/300 (83%) |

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
