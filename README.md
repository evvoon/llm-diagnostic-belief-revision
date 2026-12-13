
# When the Patient Says No: LLM Doctors Keep Their Diagnosis

An investigation into diagnostic belief revision in large
language models during simulated clinical interviews.

## Overview

Large language models can perform well on written clinical
cases but struggle when required to gather information through
patient interviews.

This work investigates whether these failures arise not only
from the questions models ask, but also from how they update
their diagnostic beliefs in response to patient answers.

## Methodology

- Evaluation of four open-weight language models from the
  Gemma and Qwen families.
- 880 held-out simulated patient interviews per model
  using DDXPlus.
- A Bayesian reference for evaluating diagnostic belief
  updates after each patient response.
- Separate probability elicitation prompts to avoid exposing
  models to their previously reported estimates.
- Controlled experiments examining comprehension, reasoning
  and question-selection strategies.

## Key Findings

- Diagnostic accuracy ranged from 62–74% on written cases,
  compared with 21–41% during interactive interviews.
- Models with reasoning disabled retained a median of
  95–100% of their previous belief in diagnoses contradicted
  by negative evidence, compared with 3–7% under Bayesian
  updating.
- Models understood patients' denials but frequently failed
  to revise their diagnostic probabilities accordingly.
- Reasoning improved belief revision for less likely
  diagnoses, but models remained resistant to evidence
  contradicting strongly favoured diagnoses.
- Information-optimal questioning improved Bayesian
  diagnostic accuracy, while language models performed
  better with questions more likely to receive positive
  responses.

## Manuscript

[Read the research manuscript (PDF)](./manuscript.pdf)

## Code Availability

The experimental code and reproduction instructions are
not yet publicly available.

## Limitations

This study uses simulated patient data from DDXPlus.
Further research is needed to determine whether the findings
generalise to real clinical interactions.

This work is intended for research purposes and has not
been validated for clinical use.

## Research Areas

Machine Learning · Large Language Models · Bayesian
Inference · Medical AI · Uncertainty Quantification
