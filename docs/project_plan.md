# Project Plan

## Project
**Flight Delay Prediction** — Big Data project using BTS flight records, PySpark, Spark SQL, Spark ML, and Power BI.

## Business problem
Flight delays affect airline operations and passenger experience. The project will analyze historical departure delays and predict whether a flight is delayed by 15 minutes or more.

## Proposed target
Departure Delay >= 15 minutes. Verify the exact BTS field definition and units before creating the label.

## Scope and guardrails
- Use only information available before scheduled departure as model features.
- Exclude post-outcome fields such as actual departure time and arrival delay from predictors.
- Use chronological train/test separation.
- Start with one baseline model; add one comparison only if time permits.
- State limitations and avoid unsupported causal claims.

## Instructor workflow
1. Goal
2. Data
3. Initial EDA
4. Data Cleaning & Transformation (PySpark)
5. Feature Engineering
6. Spark ML
7. Analysis (Spark SQL)
8. Analysis Results: Descriptive, Diagnostic, Predictive, Prescriptive
9. Power BI
10. Documentation, Presentation, GitHub

## Four-day execution plan

### Day 1 — Goal, Data, Initial EDA
- Member 1: download data, define period/scope, document source and columns.
- Member 2: initial EDA and analysis questions.
- Member 3: load and inspect data with PySpark.
- Member 4: review candidate target and pre-departure features.
- Member 5: define evaluation protocol and metrics.
- Member 6: prepare dashboard/report scaffold.

### Day 2 — Cleaning and core analysis
- Member 3: complete cleaning/transformation and publish clean data.
- Member 2: begin Spark SQL analysis on clean data.
- Member 4: feature engineering and model-ready data.
- Member 5: review evaluation design.
- Member 6: build initial dashboard pages.
- Member 1: complete data dictionary and source documentation.

### Day 3 — Spark ML, results, dashboard
- Member 4: train baseline and optional comparison model.
- Member 5: evaluate, interpret, and draft recommendations.
- Member 2: finish Spark SQL findings and charts.
- Member 6: integrate analysis and model results in Power BI.
- Member 1: consolidate report and README.
- Member 3: verify cleaning pipeline reproducibility.

### Day 4 — Documentation, presentation, demo
- Run the workflow end-to-end and fix execution issues.
- Review dashboard, charts, filters, and model outputs.
- Finish report, README, slides, and GitHub files.
- Prepare a practical demo covering data, PySpark, Spark SQL, Spark ML, and results.
- Ensure every member can explain their contribution and the overall workflow.

## Milestones
- M1: Dataset and scope confirmed.
- M2: Cleaned dataset and cleaning log completed.
- M3: Spark SQL analysis and feature set completed.
- M4: Model trained and evaluated.
- M5: Dashboard, report, README, and demo ready.

Update this plan if the actual schedule or scope changes.
