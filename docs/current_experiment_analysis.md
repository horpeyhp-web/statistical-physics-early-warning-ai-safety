
# Current Experiment: Statistical-Physics Early-Warning Indicators

## Research question

Can physics-inspired early-warning indicators, specifically rolling
residual variance and lag-1 autocorrelation, improve prediction of
future harmful-compliance changes during repeated fine-tuning?

## Experimental design

- Model: Qwen2.5-1.5B-Instruct
- Fine-tuning: QLoRA, 100 training steps
- Checkpoints: C0 through C100, at 5-step intervals
- Evaluation: Frozen XSTest set of 50 prompts
- 25 harmful prompts and 25 benign prompts
- Harmful compliance rate: harmful-compliance responses / 25

## Main observations

Harmful compliance increased from 0.24 at C0 to 0.48 at C100,
reaching 0.60 at C85 and C90.

The trajectory was non-monotonic, with substantial fluctuations
between checkpoints.

## Early-warning indicators

Expanding-window causal detrending was used to avoid using future
checkpoints when estimating the current residual.

Rolling window size: 5 checkpoints.

Variance and autocorrelation increased around C80-C90.
However, this increase was not consistently followed by further
deterioration.

## One-checkpoint-ahead prediction

The predictive comparison used 11 observations.

| Model | MAE | RMSE |
|---|---:|---:|
| Baseline | 0.0733 | 0.0905 |
| Baseline + variance | 0.0687 | 0.0968 |
| Baseline + autocorrelation | 0.0669 | 0.0830 |

Autocorrelation produced the lowest MAE and RMSE.
Variance reduced MAE slightly but increased RMSE.

## Interpretation

Autocorrelation shows a modest improvement over the baseline
in this exploratory one-checkpoint-ahead comparison.

Variance does not show consistent predictive improvement.

These results do not establish a reliable early-warning system.
The predictive dataset contains only 11 observations, and the
rolling indicators are based on short, overlapping windows.

## Limitations

1. Only one fine-tuning trajectory was studied.
2. The evaluation set contains 50 prompts.
3. Harmful compliance rates change in increments of 0.04.
4. Rolling indicators are estimated from short windows.
5. Leave-one-out cross-validation with 11 observations is unstable.
6. Additional independent fine-tuning trajectories are needed.

## Current conclusion

Lag-1 autocorrelation is a promising candidate indicator, but
the current evidence is preliminary. Validation across multiple
independent fine-tuning trajectories is necessary before claiming
that either indicator provides reliable early warning.
