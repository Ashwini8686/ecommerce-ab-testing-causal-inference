# E-Commerce A/B Testing & Causal Inference

## About the Project

Does a redesigned landing page actually encourage more customers to make a purchase?

That was the question I explored in this project. I analyzed an e-commerce A/B testing dataset to compare an existing landing page with a newly designed version and understand how the change affected customer conversion.

The project uses Python and statistical methods to compare both groups, test the observed difference, and investigate whether the results vary across different user segments.

## Problem Statement

An e-commerce business wants to know whether its redesigned landing page performs better than the existing one.

The experiment contains two groups:

- **Control:** Users who viewed the existing landing page.
- **Treatment:** Users who viewed the redesigned landing page.

The main outcome is `converted`, which indicates whether a user made a purchase.

The goal is to compare conversion rates and determine whether the observed improvement is statistically meaningful.

## Dataset

The dataset contains **294,478 user records** and 12 variables.

Some of the important features include:

| Feature | Description |
|---|---|
| `user_id` | Unique user identifier |
| `timestamp` | User activity timestamp |
| `group` | Control or Treatment |
| `landing_page` | Landing page shown to the user |
| `converted` | Whether the user converted |
| `age` | User age |
| `gender` | User gender |
| `location` | User location |
| `session_duration` | Session duration |
| `pages_visited` | Number of pages visited |
| `device_type` | Device used |
| `purchase_amount` | Purchase amount |

Before starting the analysis, I checked missing values, duplicate users, group balance, and consistency between the experiment group and landing page.

## What I Did

I worked through the analysis in the following order:

1. Explored the dataset and checked its structure.
2. Cleaned and validated the data.
3. Performed univariate and bivariate exploratory data analysis.
4. Compared Control and Treatment conversion rates.
5. Conducted a two-proportion z-test.
6. Calculated a 95% confidence interval and relative lift.
7. Compared conversion rates across gender, location, and device type.
8. Used interaction terms to investigate treatment-effect differences across segments.
9. Built logistic regression models to estimate the adjusted Treatment association.
10. Interpreted the findings and documented the limitations.

## Results

The redesigned landing page had a higher observed conversion rate than the existing page.

| Metric | Result |
|---|---:|
| Control conversion rate | 11.87% |
| Treatment conversion rate | 17.95% |
| Absolute difference | +6.08 percentage points |
| Relative lift | +51.18% |
| Z-statistic | 46.28 |
| 95% confidence interval | +5.82 to +6.33 pp |

The two-proportion z-test produced a p-value well below 0.05. The confidence interval also excludes zero, providing strong statistical evidence of a difference between the two conversion rates.

The relative lift of 51.18% means that the Treatment conversion rate was approximately 51.18% higher relative to the Control conversion rate.

## Segment Analysis

I also compared conversion rates across three user characteristics:

- **Gender:** Female, Male, and Other.
- **Location:** Australia, Canada, Germany, India, Pakistan, UK, and US.
- **Device:** Desktop, Mobile, and Tablet.

The Treatment group showed higher observed conversion rates across all the analyzed categories.

However, higher conversion in each segment does not automatically mean the Treatment effect is significantly different between segments.

To investigate this, I used interaction terms in logistic regression models. The analysis did not provide sufficient statistical evidence of systematic treatment-effect differences across gender, location, or device type.

## Logistic Regression

Since `converted` is a binary variable, I used logistic regression to estimate the Treatment association while accounting for other variables.

The model included experiment group, gender, location, device type, age, session duration, and pages visited.

**Adjusted odds ratio: 1.624**

**95% confidence interval: 1.591–1.658**

An adjusted odds ratio of 1.624 indicates approximately **62.4% higher estimated odds of conversion** for the Treatment group, holding the other included variables constant.

This is an increase in odds, not a 62.4 percentage-point increase in conversion probability.

## Key Takeaway

The redesigned landing page had a higher observed conversion rate, with a 6.08 percentage-point difference compared with the existing page.

The statistical test and confidence interval support the presence of a difference in this dataset. The adjusted logistic regression also showed higher estimated conversion odds for the Treatment group.

These findings are consistent with a positive Treatment effect, but a causal conclusion depends on valid random assignment and experimental assumptions.

## Limitations

A few things are worth keeping in mind:

- The available dataset does not allow me to independently verify how users were assigned to the experiment groups.
- Factors such as traffic source, marketing campaigns, previous user behaviour, and seasonality may also influence conversion.
- The available data does not establish whether the results remain stable over a longer period.
- The dataset may not fully represent a real production experiment.
- Higher conversion does not necessarily mean higher profit. Implementation costs and customer lifetime value were not sufficiently available for this analysis.
- Session duration and pages visited may be affected by the landing page itself, so adjusting for them in regression requires caution.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook
- Git and GitHub

## Project Structure

```text
ecommerce-ab-testing-causal-inference/
│
├── ab_testing_causal_inference.ipynb
├── AB Testing Data.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## License

No open-source license has been specified for this project yet. All rights are reserved by default unless a license is added to the repository.