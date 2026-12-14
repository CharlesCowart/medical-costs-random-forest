# Medical Cost Prediction with Random Forest

**Authors:** Charles Cowart and Marceli Okonski

## Overview

What drives medical insurance costs, and how accurately can we predict them for an individual?

Some patterns are obvious, such as smokers generally paying more. This project goes further and uses a random forest regression model to estimate the specific charges a person is likely to face, and to identify which factors matter most.

## Dataset

[Medical Cost Personal Datasets](https://www.kaggle.com/datasets/mirichoi0218/insurance) (`insurance.csv`) from Kaggle: 1,338 insured individuals in the United States.

| Feature | Description |
|---|---|
| `age` | Age of the primary beneficiary |
| `sex` | Sex of the beneficiary |
| `bmi` | Body mass index |
| `children` | Number of dependents covered |
| `smoker` | Smoking status |
| `region` | Residential region in the US |
| `charges` | Medical costs billed by insurance (target) |

## Approach

1. Explore and clean the data
2. Encode categorical features
3. Train a random forest regressor
4. Evaluate performance and examine feature importance
