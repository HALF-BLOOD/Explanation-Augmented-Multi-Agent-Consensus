# runs/v3

updated 2026-12-08 08:54 UTC, +448 this session, stopped: question 174 waiting on gemini-flash-lite  
gemini-flash-lite benched: daily quota used up

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 174/300 | 174/300 | 173/300 | 173/300 | 173/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 174/300 (98%) | 174/300 (84%) | 174/300 (79%) | 174/300 (97%) | 174/300 (85%) |
| cot:qwen27b | 174/300 (99%) | 174/300 (72%) | 174/300 (76%) | 174/300 (96%) | 174/300 (84%) |
| cot:gemini-flash-lite | 174/300 (95%) | 174/300 (82%) | 174/300 (79%) | 173/300 (98%) | 173/300 (85%) |
| excre | 174/300 (98%) | 174/300 (83%) | 174/300 (84%) | 173/300 (98%) | 173/300 (92%) |
| mad | 174/300 (97%) | 174/300 (84%) | 174/300 (83%) | 173/300 (98%) | 173/300 (91%) |
| sc:gemini-flash-lite | 174/300 (97%) | 174/300 (84%) | 173/300 (79%) | 173/300 (98%) | 173/300 (86%) |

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
