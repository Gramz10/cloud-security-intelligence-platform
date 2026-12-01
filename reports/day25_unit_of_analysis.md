# Day 25 — Unit of Analysis and Observational Dependence

**Career Skills Track:** Phase 2 — Statistical Reasoning  
**Completed:** November 30, 2026

## Objective

Understand how the unit of analysis affects statistical independence, behavioral baselines, and machine learning evaluation.

## Key Findings

**Selected unit: Identity-day**

Identity-day is the most appropriate unit for identifying unusual daily behavior because it allows us to compare each identity's activity against its historical baseline.

- **Event:** Too granular to directly represent daily behavior.
- **Identity-day:** Captures daily patterns and deviations from normal activity.
- **Identity:** Aggregating across all days can conceal unusual daily spikes.

## Independence and Sampling

Comparing two hypothetical datasets:

- **1,000 events from 10 identities:** Repeated observations can help establish behavioral baselines for individual identities, provided the events span sufficient time. However, observations from the same identity may be dependent.
- **1,000 events from 1,000 identities:** Provides broader identity coverage but only one observation per identity, making it insufficient for establishing individual historical baselines.

**Key takeaway:** More observations do not necessarily mean more independent evidence. The appropriate dataset depends on the analytical question.

## Machine Learning Implications

Randomly splitting related events into training and testing datasets can produce overly optimistic performance estimates if similar activity appears in both.

For our Cloud Security Intelligence Platform, chronological splitting and past-only features are more appropriate for evaluating future behavior.

## Reflection

I learned that selecting the right unit of analysis is essential for meaningful statistical comparisons. Repeated observations help establish identity-level baselines, while the number of distinct identities determines how broadly we can study user behavior.

I also learned why dependence between observations matters when evaluating machine learning models.

## Limitations

Our examples are hypothetical. Identity-level baselines require sufficient historical coverage, and chronological splitting alone does not eliminate all dependence or leakage risks.

## Next Step

**Day 26:** Simulate sampling variation using NumPy and examine how sample size affects the stability of statistical estimates.