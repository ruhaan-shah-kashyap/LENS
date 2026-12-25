# LENS

LENS is an exploratory machine-learning research project investigating the impact of order of presentation and input representation on neural network learning dynamics.

## Research question

How does the order in which training examples are shown influence what a neural network learns, given matching exposure to the examples?

The project started by looking at various potential research directions, including optimizer state interventions, reliance on shortcuts, and training order effects. The previous research directions were explored and found wanting relative to the literature and preliminary experimentation.

## Current status

**Exploratory; no novel method or result has been established yet.**

The current line of experiments uses carefully crafted synthetic classification tasks to investigate training order, learning trajectory, data splits, and input representations. The experiments are expected to uncover any problems in methodology before a more thorough study is attempted.

### Work completed

- Literature discovery and curation with known coverage limitations.
- Coordinate-invariance diagnosis showing how raw gradients can change under reparameterization which preserves the function in a controlled setting.
- Shortcut-reliance benchmark. The results are exploratory and obtained using a small number of seeds; none of the tested diagnostics show reliable predictive power.
- Training-order baseline in which examples receive equal amounts of attention across tasks and optimizers. Observed effects on ordering appear limited and inconsistent between tasks.
- Validation audit showing that the proposed structural score does not behave as a reliable learning difficulty measure. The labels “easy-to-hard” and “hard-to-easy” should therefore not be used as validated difficulty curriculum.
- Generalization split audit discovering an out-of-vocabulary embedding confound: some test tokens have embedding rows which never receive training updates.
- Architecture audit revealing inconsistency in training fit across different configurations. These comparisons do not constitute evidence for superiority of one representation over another.

### Important limitations

- Synthetic tasks are not evidence of behavior on language models or realistic datasets.
- Several experiments only use five seeds and should be considered exploratory.
- Some experimental comparisons have been invalidated or weakened by split, representation, or training fit confounds.
- There is related literature on the effect of data ordering, curricula, grokking, and training stream structure. Reproduction or extension would not demonstrate novelty on its own.
- A later convergence and representation audit has been prepared, but has not been reported yet.
- No GPU-scale experiment has been approved so far. Higher compute availability would not address current problems with validity and novelty of the findings by itself.

## Reproducibility and research integrity

The intended contents of this repository include original project code, experiment configurations, synthetic task generators, seeds, analysis scripts, and project-generated outputs. External papers and datasets should be cited but not duplicated in this repository.

Do not silently remove experiments, negative results, and audit reports. All future claims should explicitly identify the experiment, sample size, task, split, baseline, and uncertainty.

## Planned repository layout

- `experiments/` – runnable experiment scripts
- `configs/` – experiment settings and seeds
- `analysis/` – analysis and audit scripts
- `results/` – project-generated summaries and reports
- `docs/` – research notes, protocols, and literature references

This repository is being initialized prior to transfer of the full Kaggle workspace. The directory structure described above indicates the intended organization; it does not imply that all the files are available yet.

## Reproduction

The experiments were performed using Kaggle notebook with Python and PyTorch. Exact environment versions, commands and run instructions will be provided with the corresponding scripts once the files are transferred and reviewed. Do not assume that a result is reproducible from the README alone.

## Research status statement

LENS is a work in progress. Currently, it is an exploratory investigation with several negative and diagnostic findings, not a validated new optimizer or learning algorithm.
