# LENS

LENS is my independent machine-learning research project. I'm studying whether the order training examples are shown in, and the way inputs are represented, can affect how neural networks learn.

This is still an early experimental-audit project. I'm checking the research question, code, and evaluation setup before making bigger claims. So far, I have not established a new method or a reliable effect that applies generally.

## What I'm investigating

The main question is how training-example order and input representation might interact with learning dynamics when the amount of training exposure is controlled.

I'm starting with synthetic algorithmic tasks because they make it easier to control the experiments. Right now, I'm checking task definitions, data splits, representations, convergence, evaluation code, and reproducibility.

## Current status

- I have run exploratory CPU experiments and several validity checks.
- The pipeline is still being reviewed. Automated readiness checks do not automatically approve larger experiments.
- No GPU-scale experiment has been approved.
- I am not claiming novelty, superiority, or publication readiness.
- Detailed metrics, raw outputs, and working research files are not being published here yet.

## Research integrity

I plan to keep negative, inconclusive, and failed experiments in the private research record too. I will only draw conclusions after checking the controls, baselines, statistics, and independent replications.

A script being in the repository does not mean I have run that experiment. I need to record execution status, environment, configuration, and reproducibility evidence separately.

## What belongs in this repository

For now, this is just a public project overview. It is not the main archive for experimental data, private notes, checkpoints, or unpublished research.

Please do not add private datasets, credentials, access tokens, personal information, raw experiment outputs, model checkpoints, or unpublished research materials here.

## Limitations

This project is still exploratory. Results on synthetic benchmarks alone cannot show that an effect will carry over to realistic machine-learning workloads. I also need to finish the literature review and validity audits before making any claim about research novelty.