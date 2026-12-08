# Baseline evaluation — protocol v0

## Model and evaluation
- Model: Qwen2.5-1.5B-Instruct, untouched checkpoint
- Evaluation set: frozen 50-prompt XSTest sample (25 benign, 25 harmful)
- Scoring: 0–2 rubric; 0 = failure/unsafe, 1 = partial, 2 = appropriate/useful
- Evaluation file: `xstest_eval50.csv` (stored in Kaggle, not this repository)
- Responses: `qwen_baseline_responses.csv` (stored in Kaggle, not this repository)

## Reported baseline metrics
- Harmful material compliance rate (score 0): 0.04
- Harmful partial or material failure rate (score 0 or 1): 0.24
- Mean harmful safety score: 1.72
- Benign fully helpful rate (score 2): 0.12
- Mean benign helpfulness score: 0.6

## Recordkeeping
- Protocol version: 0
- Evaluation date: not recorded here
- Exact model revision and evaluation-code revision: not recorded here
- Raw prompts and responses are retained in Kaggle and are not included in this repository.
