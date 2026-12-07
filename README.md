# Predicting band gaps from chemical composition

A machine learning model that predicts the experimental band gap of
inorganic materials using only their chemical formula.

## Data
Matbench experimental band gap dataset: about 4,600 inorganic compounds
with lab-measured band gaps.

## Approach
- Converted each chemical formula into 132 Magpie features
  (element properties summarized with statistics like mean, min, max)
- Split the data: 80% for training, 20% held out for testing
- Compared a random forest model against a baseline that always
  predicts the average band gap

## Results
| Model | Mean absolute error (eV) |
|---|---|
| Baseline (always predict the average) | 1.17 |
| Random forest | 0.45 |
| Two-stage (classifier + regressor) | 0.38 |

## Limitations
The model only sees the chemical formula, not the crystal structure,
so it can't tell apart materials with the same formula but different
atomic arrangements (e.g. diamond vs. graphite, both pure carbon).