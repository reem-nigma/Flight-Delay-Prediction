# Feature Engineering

## Target definition
Proposed binary target: 1 when departure delay is at least 15 minutes; otherwise 0 for eligible completed flights. Verify the BTS field name, units, and treatment of cancelled/diverted flights before implementation.

## Feature availability rule
Only use information available before scheduled departure. Exclude actual departure time, arrival delay, elapsed actual times, and any post-outcome or downstream information.

## Feature inventory
| Feature | Source column(s) | Transformation | Available before scheduled departure? | Leakage review |
|---|---|---|---|---|
| Pending | Pending | Pending | Pending | Pending |

## Preprocessing
Document numeric and categorical handling, encoding, scaling if used, and null treatment. Fit all learned transformations on training data only.

## Data split
Use a chronological split. Record cutoff dates and ensure no future records enter training relative to test.

## Validation checklist
- [ ] Target verified against BTS documentation
- [ ] Cancelled/diverted flight policy documented
- [ ] Each feature passes availability review
- [ ] No target leakage
- [ ] Train/test split is chronological
- [ ] Preprocessing fitted on training data only
