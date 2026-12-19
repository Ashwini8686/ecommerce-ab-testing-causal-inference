# E-Commerce A/B Testing & Causal Inference

## Overview

Does a redesigned landing page actually improve customer conversion?

I explored this question using an e-commerce dataset containing **294,478 user records**. The project compares an existing landing page (Control) with a redesigned version (Treatment) to understand their impact on conversion.

## Dataset

The dataset contains 12 variables, including experiment group, landing page, conversion status, age, gender, location, session duration, pages visited, and device type.

## Analysis

- Cleaned and validated the dataset by checking missing values, duplicates, and experiment group consistency.
- Performed exploratory data analysis to understand user behavior and conversion patterns.
- Used a two-proportion z-test to compare conversion rates.
- Calculated a 95% confidence interval and relative lift.
- Compared results across gender, location, and device segments.
- Used interaction terms to examine differences in treatment effects.
- Built logistic regression models to estimate adjusted conversion odds.

## Key Results

| Metric | Result |
|---|---:|
| Control conversion | 11.87% |
| Treatment conversion | 17.95% |
| Absolute difference | +6.08 percentage points |
| Relative lift | +51.18% |
| Z-statistic | 46.28 |
| 95% confidence interval | +5.82 to +6.33 pp |
| Adjusted odds ratio | 1.624 |
| Adjusted OR 95% CI | 1.591–1.658 |

The Treatment group showed higher observed conversion. The interaction analyses did not provide sufficient evidence of systematic differences across gender, location, or device.

## Limitations

Random assignment could not be independently verified from the available dataset. Other factors, such as traffic source and seasonality, may influence conversion. The results also do not establish profitability or long-term performance.

## Technologies

Python · Pandas · NumPy · SciPy · Statsmodels · Matplotlib · Seaborn · Jupyter Notebook

## Project Structure

```text
ecommerce-ab-testing-causal-inference/
├── ab_testing_causal_inference.ipynb
├── requirements.txt
├── .gitignore
├── README.md
└── AB Testing Data.csv
```