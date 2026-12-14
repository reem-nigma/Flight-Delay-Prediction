# Analysis and Modeling

This document records Spark SQL analysis, feature engineering, model development, and reproducibility details.

## A. Spark SQL analysis
- Owner: Member 2
- Input: validated cleaned dataset
- Notebook: confirm final notebook path
- Spark version: Pending

### Analysis questions
1. How do departure-delay rates differ by airline?
2. Which origin airports have higher delay rates or average delays?
3. How do delays vary by weekday, month, and scheduled departure time?
4. How does the share of flights delayed by 15 minutes or more vary across groups?

Adjust questions to the fields and time coverage actually available.

| ID | Business question | Query/notebook cell | Output/evidence | Finding |
|---|---|---|---|---|
| SQL-01 | Pending | Pending | Pending | Pending |

Validation:
- Record group sizes and denominators.
- Handle null categories explicitly.
- Use the intended eligible-flight population for rates.
- Do not infer causal explanations from grouped comparisons alone.

## B. Feature engineering
### Target
Proposed binary target: 1 when departure delay is at least 15 minutes, otherwise 0 for eligible completed flights. Verify the official BTS field definition, units, and cancelled/diverted-flight policy first.

### Feature availability
Only use information that would be available before scheduled departure. Exclude actual departure time, arrival delay, actual elapsed times, and other post-outcome information.

| Feature | Source column(s) | Transformation | Available before scheduled departure? | Leakage review |
|---|---|---|---|---|
| Pending | Pending | Pending | Pending | Pending |

### Preprocessing and split
Document numeric/categorical handling, encoding, scaling if used, and null treatment. Use a chronological train/test split and record the cutoff. Fit learned preprocessing transformations on training data only, then apply them to test data.

Checklist:
- [ ] Target definition verified.
- [ ] Cancelled/diverted flight policy documented.
- [ ] Every feature passes availability review.
- [ ] No target leakage identified.
- [ ] Chronological split recorded.
- [ ] Preprocessing fitted on training data only.

## C. Spark ML model development
- Owner: Member 4
- Framework: Spark ML
- Notebook/path: Pending
- Dataset/features version: Pending

### Baseline model
- Algorithm: Pending
- Pipeline stages: Pending
- Input features: Pending
- Parameters: Pending
- Training date/commit: Pending

### Optional comparison model
Add only if time and compute resources permit.
- Algorithm and reason: Pending
- Parameters: Pending

### Reproducibility
Record Spark version, split dates, feature list, relevant random seed, pipeline configuration, and model artifact path.

## Handoff
Link the SQL notebook/results, feature-generation notebook, model pipeline, and output artifacts. Record assumptions and unresolved issues.
