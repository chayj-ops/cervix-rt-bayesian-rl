# Response-Guided Radiotherapy Dose De-escalation in Cervical Cancer Using Bayesian Inference and Reinforcement Learning

This repository contains the simulation code for a study of individualized external beam radiotherapy (EBRT) in locally advanced cervical cancer. Sequential Bayesian inference estimates patient-specific tumor dynamics from delivered doses and serial tumor volume measurements. A policy trained with proximal policy optimization (PPO) uses these estimates to select fraction doses after the first 10 fixed-dose fractions.

## Repository structure

| Directory | Contents |
| --- | --- |
| [`cohort_generation/`](cohort_generation/) | Sample virtual patients, screen their response to conventional EBRT, and generate training and test cohorts. |
| [`main_experiment/`](main_experiment/) | Simulate tumor response, train the Original and Bayesian-in-the-loop PPO policies, and evaluate adaptive schedules against fixed-dose EBRT. |
| [`robustness/`](robustness/) | Evaluate the policy under perturbations to tumor biology, initial parameter estimates, and tumor volume observations. |

## Getting started

Use Python 3.11 or later. Install the dependencies from the repository root.

```bash
python -m pip install -r main_experiment/requirements.txt
```

The [experiment reproduction guide](Cervix_RL_Experiment_Reproduction_Guide.docx) provides commands for cohort generation, policy training, evaluation, and robustness analysis. To reproduce the reported runs, obtain the original configuration and cohort CSVs separately. Evaluation of pretrained policies also requires the corresponding checkpoints and saved population prior.

The code is intended for simulation research.
