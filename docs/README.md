# Project Documentation

This folder is the source of truth for project decisions, methods, results, and handoffs. Update the relevant document as each task progresses; include dates, authors/team member numbers, evidence, and links to notebooks or commits where useful.

## Documentation index

| File | Purpose |
|---|---|
| [project_plan.md](project_plan.md) | Scope, workflow, four-day execution plan, and milestones |
| [team_responsibilities.md](team_responsibilities.md) | Six-member ownership and handoff expectations |
| [meeting_notes.md](meeting_notes.md) | Meeting notes, decisions, and action items |
| [data_documentation.md](data_documentation.md) | BTS source, period, extraction, schema, and limitations |
| [data_cleaning_log.md](data_cleaning_log.md) | Cleaning decisions, before/after checks, and rationale |
| [eda_findings.md](eda_findings.md) | EDA questions, charts, and evidence-based findings |
| [spark_sql_analysis.md](spark_sql_analysis.md) | Spark SQL questions, queries, and outputs |
| [feature_engineering.md](feature_engineering.md) | Target, features, availability, and transformations |
| [model_documentation.md](model_documentation.md) | Model pipeline, algorithms, parameters, and reproducibility |
| [model_evaluation.md](model_evaluation.md) | Evaluation protocol, metrics, comparisons, and limitations |
| [dashboard_documentation.md](dashboard_documentation.md) | Power BI pages, measures, filters, and data sources |
| [final_report.md](final_report.md) | Final report outline and submission checklist |

## Documentation rules

1. Do not invent results. Mark unfinished items as **Pending**.
2. Record why a cleaning, feature, or modeling decision was made.
3. Record the dataset version/period and the notebook or commit that produced each result.
4. Keep raw data and credentials out of Git.
5. Use consistent column names and date/time definitions across notebooks and dashboard.
