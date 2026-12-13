# When the Patient Says No: LLM Doctors Keep Their Diagnosis

Investigating diagnostic belief revision in large language models during simulated clinical interviews.

## Overview

Large language models perform well on written clinical cases but struggle when required to gather information through patient interviews. While existing research largely focuses on improving which questions models ask, this study investigates how models update their diagnostic beliefs in response to patient answers.

## Methodology

- Evaluated four open-weight language models:
  - Gemma 4 E4B
  - Gemma 4 26B-A4B
  - Qwen3.5-4B
  - Qwen3.5-9B
- Conducted experiments on 880 held-out simulated patients per model using DDXPlus.
- Constructed a Bayesian reference using approximately 1.03 million training records.
- Compared model belief updates against Bayesian updates using the models' own prior probabilities.
- Elicited diagnostic probabilities through separate prompts without exposing models to their previous estimates.
- Conducted controlled experiments examining comprehension, reasoning and question-selection strategies.

## Key Findings

- Diagnostic accuracy ranged from 62–74% on written cases to 21–41% during model-led interviews across the six configurations tested.
- Models with reasoning disabled retained a median of 95–100% of their previous belief in diagnoses contradicted by negative evidence, compared with 3–7% under Bayesian updating.
- Comprehension checks showed that models correctly recognised patients' denials in 84–100% of cases immediately after the response.
- Enabling reasoning helped models revise less likely diagnoses, but they remained resistant to evidence contradicting strongly favoured diagnoses.
- Information-optimal questions received negative responses 83–84% of the time. Compared with positive-seeking questions, they improved Bayesian diagnostic accuracy by 6–10 percentage points but reduced LLM accuracy by 8–23 percentage points.

## Manuscript

[Read the research manuscript (PDF)](./manuscript.pdf)

## Code Availability

The experimental code and reproduction instructions are not yet publicly available.

## Limitations and Future Work

DDXPlus uses simulated patient data, and the Bayesian reference relies on the dataset's underlying assumptions.

Future research could investigate whether external probabilistic belief tracking improves diagnostic reliability and whether these findings generalise to real clinical interactions.

This work is intended for research purposes and has not been validated for clinical use.
