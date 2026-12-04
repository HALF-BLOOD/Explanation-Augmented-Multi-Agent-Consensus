# runs/v3

updated 2026-12-04 07:27 UTC, +213 this session

questions finished by every system that runs them

| gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|
| 107/300 | 107/300 | 107/300 | 106/300 | 106/300 |

done / total (accuracy so far)

## core

| system | gsm8k | strategyqa | truthfulqa | arc_challenge | mmlu |
|---|---|---|---|---|---|
| cot:gptoss120b | 107/300 (99%) | 107/300 (80%) | 107/300 (81%) | 107/300 (98%) | 106/300 (81%) |
| cot:qwen27b | 107/300 (99%) | 107/300 (68%) | 107/300 (79%) | 107/300 (95%) | 106/300 (82%) |
| cot:gemini-flash-lite | 107/300 (95%) | 107/300 (79%) | 107/300 (79%) | 107/300 (99%) | 106/300 (81%) |
| excre | 107/300 (98%) | 107/300 (80%) | 107/300 (88%) | 107/300 (98%) | 106/300 (89%) |
| mad | 107/300 (98%) | 107/300 (80%) | 107/300 (87%) | 106/300 (98%) | 106/300 (87%) |
| sc:gemini-flash-lite | 107/300 (97%) | 107/300 (81%) | 107/300 (79%) | 106/300 (99%) | 106/300 (82%) |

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
