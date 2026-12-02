# runs/v3

updated 2026-12-02 07:34 UTC, +269 this session, stopped: question 91 waiting on gptoss120b  
gptoss120b benched: daily quota used up (TPD limit 200000)

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 90/300 | 90/300 | 90/300 | 90/300 | 90/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 91/300 (99%) | 90/300 (80%) | 90/300 (81%) | 90/300 (98%) | 90/300 (81%) |
| cot:qwen27b | 91/300 (99%) | 91/300 (70%) | 91/300 (79%) | 91/300 (95%) | 91/300 (82%) |
| cot:gemini-flash-lite | 91/300 (97%) | 91/300 (82%) | 91/300 (78%) | 91/300 (99%) | 91/300 (80%) |
| excre | 91/300 (98%) | 90/300 (81%) | 90/300 (87%) | 90/300 (98%) | 90/300 (89%) |
| mad | 90/300 (98%) | 90/300 (80%) | 90/300 (87%) | 90/300 (98%) | 90/300 (88%) |
| sc:gemini-flash-lite | 91/300 (98%) | 91/300 (84%) | 91/300 (78%) | 91/300 (99%) | 91/300 (80%) |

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
