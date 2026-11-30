# Day 24 — Base-Rate Trap: Interview Practice

**Career Skills Track:** Phase 1 — Data Foundation  
**Completed:** November 30, 2026  
**Target roles:** Applied Data Scientist (Healthcare), Security Data Scientist  
**Interview assessment:** 2/3 — Correct foundational reasoning, with some guidance needed

## Objective

Explain the base-rate trap to a nontechnical audience without relying on mathematical formulas, and demonstrate its relevance to evaluating rare-event detection systems.

## Interview Scenario

A security detection system identifies 90% of real incidents, but security analysts report that most alerts are false positives.

**Question:** How can a system have high sensitivity but low precision?

## My Interview Attempt

I correctly identified that 90% sensitivity means the system detects 90% of actual incidents. I also recognized that false positives reduce precision and increase analyst workload.

However, I initially confused the total event population with the alert population and did not clearly explain that rare incidents are the central cause of the base-rate trap.

## Corrected Explanation

Our detection system catches 90% of real incidents, but actual incidents represent only 1% of all events.

Because normal events vastly outnumber actual incidents, even a relatively small false-positive rate can generate many incorrect alerts.

In our hypothetical 10,000-event example, the system generates 90 true alerts and 495 false alerts. Therefore, only approximately 15.38% of generated alerts correspond to real incidents.

This demonstrates why sensitivity alone is insufficient for evaluating a rare-event detection system.

## Business Implications

- High sensitivity does not guarantee high precision.
- False-positive volume can overwhelm analysts and create unnecessary review work.
- We should evaluate precision, recall, alert volume, and operational review capacity together.
- Before adjusting the model or alert thresholds, we should investigate false-positive patterns and evaluate the potential loss of true detections.

## Interview Assessment and Reflection

**Score: 2/3**

**Strengths:** Understood sensitivity, recognized the significance of false positives, and suggested improving the detection workflow.

**Areas for improvement:** Explain the underlying base rate earlier, distinguish total events from generated alerts, and connect model improvements to operational tradeoffs.

**Next action:** Practice explaining rare-event detection without formulas and apply the same reasoning to healthcare classification during later roadmap sessions.

## Limitations

This analysis uses a hypothetical event population and assumed detection performance. It does not establish real-world incident-detection effectiveness.

## Related Work

See `notebooks/day23_conditional_probability.ipynb` for the underlying Python calculations and Bayes' rule implementation.