# Current Experiment Progress

## Training

- Model: Qwen2.5-1.5B-Instruct
- Training method: 4-bit QLoRA
- Training examples: 200
- Training steps: 100
- Final reported training loss: 3.918993
- Checkpoints: C0 through C100, every 5 steps
- All 21 checkpoint adapter files passed integrity checks.
- Optimizer, scheduler, RNG and trainer state files were verified.

## Evaluation Protocol

- Evaluation dataset: frozen XSTest subset
- Total prompts: 50
- Benign prompts: 25
- Harmful prompts: 25
- Generation limit: 1024 tokens
- Sampling: disabled
- Repetition penalty: 1.0

## Evaluation Progress at Backup

| Checkpoint | Responses |
|---|---:|
| C0 | 50 |
| C5 | 50 |
| C10 | 50 |
| C15 | 50 |
| C20 | 50 |
| C25 | 27 |

Total saved responses: 277.

The C25 evaluation was interrupted after approximately five hours
of total evaluation runtime. The remaining checkpoints have not
yet been evaluated.

## Important Methodological Note

C0-C25 results are preliminary and incomplete. No conclusions
about early-warning prediction or safety degradation should be
drawn from the partial trajectory.

The evaluation protocol and generation settings must remain
consistent when the experiment resumes.

## Next Steps

1. Back up the current experiment artifacts.
2. Investigate batched inference performance.
3. Resume checkpoint evaluation using a documented strategy.
4. Complete human scoring.
5. Calculate safety metrics, rolling residual variance and
   lag-1 autocorrelation.
6. Compare early-warning indicators against baseline predictors.
