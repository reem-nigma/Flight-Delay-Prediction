# Flight Delay Prediction

## Big Data Project

A Big Data project focused on analyzing historical flight departure delays and predicting whether an eligible flight will depart 15 minutes or more behind schedule. The project follows the instructor's workflow and uses Apache Spark, PySpark, Spark SQL, Spark ML, and Power BI.

## 1. Business Problem

Flight delays affect airline operations and passenger experience. This project aims to identify historical delay patterns and build a model that predicts potential departure delays using information available before the scheduled departure time.

**Proposed target:** Departure Delay >= 15 minutes.  
The exact target definition must be verified against the selected BTS dataset and its data dictionary before implementation.

## 2. Objectives

- Understand the business problem, dataset, scope, and limitations.
- Explore historical flight records.
- Clean and transform data using PySpark.
- Analyze delay patterns using Spark SQL.
- Engineer features that are available before scheduled departure.
- Train and evaluate a classification model using Spark ML.
- Organize findings into descriptive, diagnostic, predictive, and prescriptive results.
- Present key findings and model results in Power BI.
- Document the work continuously and prepare a reproducible demo.

## 3. Dataset

**Planned source:** U.S. Bureau of Transportation Statistics (BTS).

The selected data period, download link, license/terms, columns, and extraction method will be recorded in [dataset documentation](docs/02_Dataset_Documentation.md). See [data/README.md](data/README.md) for data storage rules.

## 4. Workflow

1. Goal definition
2. Data collection and understanding
3. Initial exploratory data analysis (EDA)
4. Data cleaning and transformation with PySpark
5. Feature engineering and target construction
6. Machine Learning with Spark ML
7. Analytical queries with Spark SQL
8. Results: descriptive, diagnostic, predictive, and prescriptive
9. Power BI dashboard
10. Documentation, presentation, and GitHub delivery

Initial EDA is used to understand raw data. Final analytical findings should be produced from the cleaned data. Spark SQL analysis can proceed in parallel with model development once the cleaned dataset is available.

## 5. Technology Stack

- Python
- Apache Spark / PySpark
- Spark SQL
- Spark ML
- Jupyter Notebook
- Power BI
- Git and GitHub

The exact software versions and Python dependencies will be recorded when the execution environment is selected.

## 6. Team Responsibilities

| Team member | Main responsibility |
|---|---|
| Member 1 | Goal, data collection, coordination, and source documentation |
| Member 2 | Initial EDA, Spark SQL analysis, and analytical findings |
| Member 3 | Data cleaning and transformation using PySpark |
| Member 4 | Feature engineering and Spark ML |
| Member 5 | Model evaluation, interpretation, and recommendations |
| Member 6 | Power BI dashboard and final integration |

Names and individual contributions will be added when confirmed by the team. See [team and workflow](docs/05_Team_and_Workflow.md).

## 7. Repository Structure

```text
Flight-Delay-Prediction/
├── data/
│   ├── README.md
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── README.md
├── docs/
│   ├── 01_Project_Overview.md
│   ├── 02_Dataset_Documentation.md
│   ├── 03_Data_Preprocessing.md
│   ├── 04_Analysis_and_Modeling.md
│   ├── 05_Team_and_Workflow.md
│   └── 06_Results_and_Conclusions.md
├── power_bi/
│   └── README.md
├── models/
│   └── README.md
├── reports/
│   └── README.md
└── README.md
```

See [docs/README.md](docs/README.md) for the documentation index.

## 8. Modeling and Data Quality Notes

- Verify BTS column definitions before constructing the target.
- Do not use actual departure time, arrival delay, or any post-departure/outcome information as model input.
- Use only features that would be available before the scheduled departure time.
- Prefer a chronological train/test split to reduce temporal leakage.
- Fit preprocessing and encoding steps on training data only, then apply them to the test data.
- Start with a baseline model; add at most one comparison model if time permits.
- Report class imbalance and use precision, recall, F1-score, and a confusion matrix. Accuracy may be included but should not be the only metric.
- Do not claim that the dataset proves causes of delays unless the available variables support that conclusion.

## 9. Expected Deliverables

- Dataset source, selected period, and data dictionary
- Initial EDA notebook
- Reproducible PySpark cleaning pipeline
- Spark SQL analysis and findings
- Feature engineering and Spark ML notebooks
- Model evaluation and interpretation
- Power BI dashboard file and documentation
- Concise project report
- README and supporting documentation
- Final presentation and live demo

## 10. Project Status

The repository currently contains the project structure and documentation templates. Dataset details, implementation results, team names, and measured model performance will be added as the work progresses. No results or model metrics are assumed in advance.
