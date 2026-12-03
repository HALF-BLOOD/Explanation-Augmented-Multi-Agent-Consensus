# runs/v3

updated 2026-12-03 07:36 UTC, +272 this session, stopped: question 100 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 100/300 | 99/300 | 99/300 | 99/300 | 99/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 100/300 (99%) | 100/300 (81%) | 99/300 (82%) | 99/300 (98%) | 99/300 (81%) |
| cot:qwen27b | 100/300 (99%) | 100/300 (70%) | 100/300 (79%) | 100/300 (95%) | 100/300 (82%) |
| cot:gemini-flash-lite | 100/300 (95%) | 100/300 (80%) | 100/300 (79%) | 100/300 (99%) | 100/300 (80%) |
| excre | 100/300 (98%) | 99/300 (80%) | 99/300 (88%) | 99/300 (98%) | 99/300 (88%) |
| mad | 100/300 (98%) | 99/300 (81%) | 99/300 (87%) | 99/300 (98%) | 99/300 (86%) |
| sc:gemini-flash-lite | 100/300 (97%) | 100/300 (81%) | 100/300 (79%) | 100/300 (99%) | 100/300 (81%) |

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
