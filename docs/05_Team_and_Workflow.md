# Team and Workflow

Team member names are left as placeholders until confirmed.

## Responsibilities

| Member | Main responsibility | Expected handoff |
|---|---|---|
| Member 1 | Goal, BTS data collection, source/data dictionary, coordination | Confirmed scope, source/period, dataset profile, column definitions |
| Member 2 | Initial EDA and Spark SQL analysis | EDA evidence, SQL queries, analytical findings |
| Member 3 | PySpark data cleaning and transformation | Reproducible cleaning pipeline and clean dataset |
| Member 4 | Feature engineering and Spark ML | Model-ready features, trained model, pipeline |
| Member 5 | Model evaluation and interpretation | Metrics, confusion matrix, limitations, recommendations |
| Member 6 | Power BI and final integration | Dashboard, integrated deliverables, presentation support |

## Workflow and dependencies
1. Member 1 confirms the business scope, BTS source, period, and raw dataset.
2. Members 1 and 2 inspect the raw data and establish initial EDA questions/findings.
3. Member 3 cleans and transforms the data using PySpark, documenting decisions and validation.
4. After the cleaned dataset is available:
   - Member 2 performs Spark SQL analysis.
   - Member 4 engineers eligible pre-departure features and prepares the Spark ML pipeline.
5. Member 5 evaluates the model and interprets errors and results.
6. Member 6 integrates analytical findings and model outputs into Power BI.
7. Members 1 and 6 coordinate final documentation, presentation, and demo integration.

## Handoff standard
Every handoff should include:
1. File path and commit link.
2. What was completed.
3. How to run or reproduce it.
4. Assumptions and unresolved issues.
5. Validation evidence or output.

## Shared responsibilities
- Each member documents their own decisions and work.
- Each member reviews received handoffs and reports blockers early.
- All members understand the end-to-end workflow and core Spark concepts.
- Coordination roles do not replace shared ownership.

## Decisions and action items
Record only decisions that affect scope, data, implementation, deadlines, or handoffs. Routine daily updates do not need a separate log.

| Date | Decision/action | Owner | Due date | Status |
|---|---|---|---|---|
| Pending | Pending | Pending | Pending | Pending |
