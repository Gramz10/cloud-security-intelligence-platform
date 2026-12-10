# Day 29 — Statistics Interview Practice

## Objective

Practice communicating probability, confidence intervals, and sampling bias in realistic healthcare data science interviews.

## Question 1 — Predictive Model Performance

**Scenario:** A healthcare model evaluates 5,000 patients, with a 2% adverse-outcome rate, 80% sensitivity, and 10% false-positive rate.

**Results:**
- Actual adverse outcomes: 100
- True positives: 80
- False positives: 490
- Precision: 14.03%
- Recall: 80%

**Interview score:** 2/3

**Key learning:** Recall measures the proportion of actual positive cases detected. Precision measures the proportion of flagged cases that are truly positive. A low base rate can produce low precision even when recall is relatively high.

## Question 2 — Confidence Intervals and Sampling Bias

**Scenario:** A 95% confidence interval of 4.2–4.8 days was calculated from 2,000 automatically processed insurance claims, excluding manually processed claims.

**Interview score:** 2/3

**Key findings:**
- A 95% confidence interval procedure is designed to contain the true population parameter approximately 95% of the time across repeated studies, under suitable assumptions.
- Increasing sample size generally improves precision but does not automatically remove selection bias.
- An organization-wide estimate should incorporate both automatically and manually processed claims, using representative sampling and appropriate weighting.

## Overall Assessment

**Total score:** 4/6

**Strengths:** Probability calculations, identifying sampling bias, and recommending representative data collection.

**Areas for improvement:** More precise explanations of confidence intervals and clearer communication of business implications.

## Reflection

Statistical calculations are only part of a data scientist's responsibility. Results must also be interpreted correctly, connected to business decisions, and evaluated for limitations in the underlying data.