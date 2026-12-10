# Day 30 — Hypothesis Testing: Experiment Specification

## 1. Research Question

Does an automation-assisted insurance claim review workflow reduce average task-completion time compared with the existing manual workflow?

This is a hypothetical experiment. No real organizational data is used.

## 2. Experimental Design

**Population:** Eligible insurance claim review tasks.

**Control (Group A):** Claims processed using the existing manual workflow.

**Treatment (Group B):** Claims processed using the automation-assisted workflow.

**Randomization unit:** Individual eligible claim review tasks.

**Assignment:** Randomly assign eligible tasks to Group A or Group B at a 1:1 ratio before processing. Use consistent eligibility rules across both groups and record task complexity.

Randomization helps prevent systematic differences in claim complexity between groups.

If analysts perform repeated tasks, account for analyst-level dependence and differences in experience when designing the analysis.

## 3. Hypotheses

Let:

- μA = population mean task-completion time for the manual workflow.
- μB = population mean task-completion time for the automated workflow.

**Null hypothesis (H₀):** μB − μA = 0

The automated workflow does not change average task-completion time.

**Alternative hypothesis (H₁):** μB − μA < 0

The automated workflow reduces average task-completion time.

## 4. Primary Outcome Metric

**Average task-completion time in minutes per eligible claim review**, measured consistently from the start to completion of the review task.

This is the single primary outcome metric.

## 5. Expected Effect Size

Assumed manual workflow mean: 20 minutes.

Target automated workflow mean: 15 minutes.

Expected improvement: **5 minutes per task, or 25%**.

This is a hypothetical target defined before collecting outcomes, not an observed result.

## 6. Potential Limitations

- Claim complexity could influence processing time.
- Analyst experience could affect results.
- Repeated tasks performed by the same analyst could create dependence between observations.
- Incomplete or inconsistent time measurements could distort findings.
- A small sample may produce imprecise estimates.
- Faster processing does not necessarily mean better processing quality.

## 7. Planned Evaluation

Compare mean task-completion times between groups, estimate the difference, and quantify uncertainty using an appropriate statistical analysis that accounts for the study design.

The required sample size and statistical test will be considered before analyzing outcomes.

A statistically significant result would not automatically establish that the improvement is operationally meaningful.

## Conclusion

A randomized experiment can help determine whether the automated workflow causes a reduction in average task-completion time.

By defining the hypotheses, primary metric, randomization unit, and expected effect size before collecting outcomes, we reduce the risk of misleading conclusions.