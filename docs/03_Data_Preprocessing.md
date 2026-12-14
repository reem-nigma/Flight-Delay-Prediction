# Data Preprocessing

This document combines the raw-data EDA record with the PySpark cleaning and transformation log.

## Dataset and execution details
- Raw input/version: Pending
- Clean output/version: Pending
- Notebook or script: Pending
- Owner: Member 3 (cleaning); Member 2 supports initial EDA
- Date/commit: Pending

## Initial EDA
Initial EDA must be performed on the raw dataset before cleaning.

Questions to investigate:
- What are the dataset dimensions, schema, data types, and time coverage?
- What are the distributions of scheduled departure times and delay values?
- How common are delayed, on-time, cancelled, and diverted flights?
- How do observed patterns vary by airline, airport, weekday, month, and scheduled time?
- Which fields contain missing, duplicated, invalid, or unusual values?

| ID | Question | Evidence/chart | Finding | Caveat |
|---|---|---|---|---|
| EDA-01 | Pending | Pending | Pending | Pending |

Interpretation rules:
- State denominators and time periods when reporting rates.
- Separate correlation/patterns from proven causes.
- Distinguish cancelled/diverted flights from completed flights.
- Revisit important raw-data findings after cleaning.

## Cleaning log
Record an operation only after it has been executed and validated.

| Step | Issue | Action taken | Reason | Rows before | Rows after | Validation |
|---|---|---|---|---:|---:|---|
| 1 | Pending | Pending | Pending | | | |

## Decisions to document
- **Missing values:** affected columns and justification for imputation, retention, or removal.
- **Duplicates:** duplicate criteria and number of records removed, if any.
- **Invalid values:** business rules and treatment.
- **Cancelled/diverted flights:** inclusion/exclusion policy and its effect on analysis and target eligibility.
- **Data types and timestamps:** standardized types, units, and time-zone assumptions.
- **Outliers:** investigation and reason for retaining or removing values.

## Final validation
- [ ] Raw and cleaned row counts recorded.
- [ ] Missing-value counts checked before and after.
- [ ] Duplicate criteria and counts documented.
- [ ] Data types and timestamp handling verified.
- [ ] Cancelled/diverted flight policy documented.
- [ ] Target-related exclusions documented.
- [ ] Clean output saved in the agreed processed-data location.
- [ ] Pipeline can be rerun and produces consistent results.

## Evidence and handoff
Link the notebook/script, output location, commit, and validation evidence. Do not claim a cleaning operation or result that has not been run.
