# runs/v3

updated 2026-12-07 11:39 UTC, +787 this session, stopped: question 159 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 159/300 | 159/300 | 158/300 | 158/300 | 158/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 159/300 (97%) | 159/300 (84%) | 159/300 (81%) | 158/300 (97%) | 158/300 (84%) |
| cot:qwen27b | 159/300 (99%) | 159/300 (71%) | 159/300 (77%) | 159/300 (96%) | 159/300 (84%) |
| cot:gemini-flash-lite | 159/300 (95%) | 159/300 (81%) | 159/300 (79%) | 159/300 (98%) | 159/300 (85%) |
| excre | 159/300 (97%) | 159/300 (82%) | 159/300 (85%) | 158/300 (98%) | 158/300 (92%) |
| mad | 159/300 (97%) | 159/300 (83%) | 158/300 (84%) | 158/300 (97%) | 158/300 (90%) |
| sc:gemini-flash-lite | 159/300 (97%) | 159/300 (83%) | 159/300 (80%) | 159/300 (99%) | 159/300 (85%) |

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
