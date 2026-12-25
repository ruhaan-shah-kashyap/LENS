# LENS

LENS is an exploratory machine-learning research project investigating how training-data presentation order and input representation affect neural-network learning dynamics.

The project is in the experimental-audit stage. Its findings are preliminary; no novel method or reliable general-purpose effect has been established.

## Research question

How does the order in which training examples are presented affect what a neural network learns when every example receives matched exposure?

The initial experiments use small synthetic algorithmic-classification tasks. Because their generating rules are known, they allow controlled changes to presentation order, input representation, and train/test split design.

## Current status

- Phases 1–9 have been run in Kaggle; Phase 9 completed 45 CPU runs.
- No GPU-scale experiment has been approved. The Phase 9 script printed a positive preliminary gate, but its test-performance filter was not sufficiently verified, so that output is not accepted as GPU authorization.
- No publishable novelty claim has been established.
- Results should be treated as exploratory, not as evidence that one method is generally superior.

## Experimental record

### Initial matched-exposure ordering benchmark

The first benchmark used three synthetic tasks (`affine_interaction`, `xor_interaction`, and `quadratic_interaction`), three presentation-order conditions, two optimizers, and five seeds (90 runs). Every training example was presented once per epoch.

The only relatively consistent signal appeared in the affine task with SGD: ascending and descending structural-score orders exceeded random order by approximately 3.67 and 5.23 percentage points, respectively, with the paired difference positive across all five seeds. Later validation showed that the structural score was not a valid learning-difficulty measure. These conditions therefore must not be described as easy-to-hard or hard-to-easy curricula. Other effects were small or inconsistent.

### Phase 5 — learning-difficulty validation

A per-example learning-trajectory audit tested whether the structural score predicted when examples became stably learned. The association was near zero or weakly negative across tasks. This invalidated the interpretation of the score as an example-difficulty measure. It is retained only as a structural ordering heuristic.

### Phase 6 — generalization-structure audit

The benchmark compared random pair splits with splits that withheld input-token values. The latter appeared to test out-of-distribution rule generalization, but the embedding model had untrained embedding rows for withheld token values. This representation/OOV confound means those results do not establish mathematical-rule generalization.

### Phase 7 — validity audit

Class distributions, majority-class baselines, and token exposure were audited. Test-set majority-class performance varies by task and split, so a single uniform-class chance baseline is inappropriate. The audit confirmed that the token-exposure confound in Phase 6 must be accounted for.

### Phase 8 — architecture audit

A 120-run comparison examined learned token embeddings and normalized numeric inputs across tasks and splits. Training accuracy was unexpectedly low for both architectures compared with earlier phases. This inconsistency makes the comparison uninterpretable as evidence that one representation is better. The setup requires a convergence audit before conclusions can be drawn.

### Phase 9 — convergence and representation audit (completed)

The CPU audit completed 45 runs: three synthetic tasks, three input representations, and five seeds, with training evaluated for up to 500 epochs. Runtime was approximately 8.1 minutes on CPU.

Results were strongly task-dependent. Binary inputs reached 95.78% mean test accuracy on XOR, compared with a 9.69% mean majority-class baseline, and 100% mean training accuracy. On affine and quadratic tasks, binary-input test accuracy was 27.34% and 33.05%. Learned embeddings reached 34.84% and 34.38% on affine and quadratic, respectively, with 100% training accuracy; embedding XOR test accuracy was 33.12%. Numeric inputs did not fit affine or quadratic training data adequately (mean training accuracy 21.09% and 18.23%), so those results cannot support conclusions about generalization. Numeric XOR training accuracy averaged 37.45%, with 25.47% test accuracy.

These results show a substantial interaction between task structure and representation in this benchmark. They do not establish a new learning method or general superiority of binary inputs. The unusually strong XOR result needs a direct audit of the task definition, bit encoding, and whether the representation exposes the target rule in a particularly accessible form.

**GPU gate: rejected pending correction.** The original script printed `gpu_approved: true`, but the test-performance gate did not correctly restrict the evidence to the intended random-pair split. That approval is unreliable and is not accepted. GPU training remains unapproved until the gate and experimental validity checks are corrected.

## Reproducibility and data

The experiments use synthetic tasks generated in code. The repository should preserve:

- task definitions and data-generation logic;
- training and evaluation scripts;
- random seeds and configuration files;
- per-run outputs and aggregate summaries;
- validity checks, negative findings, and audit reports.

A script's presence does not mean that its experiment has been run. Each phase should identify its execution status and environment. Kaggle paths and runtime details are environment-specific.

## Limitations

1. Most experiments use small synthetic tasks and small seed counts. Statistical estimates are exploratory.
2. The structural ordering score failed validation as a difficulty measure.
3. The original held-out-token splits confounded generalization with untrained embedding rows.
4. The Phase 8 architecture comparison showed a training-fit inconsistency that must be resolved.
5. The project has not demonstrated a robust effect across independent task families or realistic datasets.
6. The literature review identified substantial overlap between data-ordering/curriculum studies and the initial research direction. Reproducing known findings is not a novelty contribution.

## Research integrity

Negative and inconclusive results are part of the research record and should remain available. Failed experiments should not be removed to make the project appear stronger. The work should not be described as novel, validated, or publication-ready unless later evidence supports those claims.

This repository currently documents an investigation and its validity audits, not a validated new learning algorithm.

## Repository contents

Experiment code and outputs will be added from the Kaggle workspace after they are exported and checked for secrets, temporary files, and unnecessary generated data.