# Project Overview

## Project
**Flight Delay Prediction** — a Big Data project focused on airline operations.

## Business problem
Departure delays affect airline operations and passenger experience. This project will analyze historical flight data and predict whether an eligible flight's departure delay reaches 15 minutes or more.

## Objectives
- Understand the business problem and the selected BTS dataset.
- Explore raw flight records and identify data-quality issues.
- Clean and transform the data using PySpark.
- Analyze delay patterns using Spark SQL.
- Build pre-departure features and train a classification model with Spark ML.
- Evaluate results and translate findings into operational recommendations.
- Present analytical and model results in Power BI.

## Proposed target
A binary label based on departure delay of at least 15 minutes. The exact BTS field, definition, units, and treatment of cancelled/diverted flights must be verified before target construction.

## Instructor workflow
1. Goal
2. Data collection and understanding
3. Initial EDA
4. Data cleaning and transformation (PySpark)
5. Feature engineering
6. Spark ML
7. Spark SQL analysis
8. Results: descriptive, diagnostic, predictive, and prescriptive
9. Power BI
10. Documentation, presentation, and GitHub

Initial EDA describes raw data. Final analytical findings should use the cleaned dataset. Spark SQL analysis can run in parallel with feature engineering/model development after the cleaned dataset is available.

## Scope and technical guardrails
- Use only information available before scheduled departure as model input.
- Exclude actual departure time, arrival delay, and other post-outcome fields from predictors.
- Use a chronological train/test split.
- Fit learned preprocessing steps on training data only.
- Start with a baseline model; add at most one comparison model if time permits.
- Distinguish observed patterns from proven causes.

## Technology stack
Python, Apache Spark, PySpark, Spark SQL, Spark ML, Jupyter Notebook, Power BI, Git, and GitHub.

## Milestones
- **M1:** Dataset, source, period, and scope confirmed.
- **M2:** Initial EDA and cleaned dataset completed.
- **M3:** Spark SQL analysis and model-ready features completed.
- **M4:** Model trained and evaluated.
- **M5:** Dashboard, report, presentation, and demo ready.

## Execution schedule
Use the agreed team schedule and update it if the instructor's deadline or project scope changes. The detailed task ownership and dependencies are maintained in [Team and Workflow](05_Team_and_Workflow.md).

## Current status
Project scaffold and planning documentation are in place. Dataset details, implementation results, team names, and measured model performance remain pending until verified.
