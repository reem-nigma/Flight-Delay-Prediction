# Notebooks

This directory contains the Jupyter notebooks used to execute the Flight Delay Prediction workflow.

## Official notebook names

All team members must use the exact filenames below. Do not create alternative names for the same workflow stage.

| Order | Exact filename | Owner | Purpose |
|---:|---|---|---|
| 00 | `00_Data_Collection_and_Loading.ipynb` | Member 1 | Collect/load the BTS dataset, inspect the source files and schema, and validate the raw data. |
| 01 | `01_Initial_EDA.ipynb` | Members 1 and 2 | Explore the raw dataset before cleaning and document initial patterns and data-quality observations. |
| 02 | `02_Data_Cleaning_and_Transformation.ipynb` | Member 3 | Clean and transform the data using PySpark, validate the results, and save the processed dataset. |
| 03 | `03_Feature_Engineering.ipynb` | Member 4 | Verify the target, create eligible pre-departure features, and check for data leakage. |
| 04 | `04_Spark_ML_Modeling.ipynb` | Member 4 | Build, train, and save the Spark ML classification pipeline/model. |
| 05 | `05_Spark_SQL_Analysis.ipynb` | Member 2 | Analyze the cleaned dataset using Spark SQL and document query outputs and findings. |
| 06 | `06_Model_Evaluation_and_Interpretation.ipynb` | Member 5 | Evaluate model performance, interpret errors, and prepare evidence for recommendations. |

## Execution order and dependencies

1. Member 1 completes data collection/loading and confirms the dataset source, selected period, and schema.
2. Members 1 and 2 perform initial EDA on the raw dataset.
3. Member 3 completes PySpark cleaning/transformation and provides the validated processed dataset.
4. After the processed dataset is available, Member 2 can work on Spark SQL analysis while Member 4 works on feature engineering and Spark ML.
5. Member 5 evaluates the trained model and interprets its results.
6. Member 6 uses the validated analysis and model outputs to build the Power BI dashboard. The Power BI project belongs in `power_bi/`, not in a notebook.

## Notebook standards

- Use the exact filenames in the table above.
- At the top of each notebook, state its objective, owner, input files, and expected outputs.
- Keep paths configurable; avoid machine-specific absolute paths.
- Do not duplicate raw or processed datasets inside this directory.
- Keep raw data unchanged in `data/raw/` and processed outputs in `data/processed/`.
- Document important decisions and verified findings in the relevant files under [docs](../docs/README.md).
- Do not record unverified results as facts.
- Restart the kernel and run the notebook from top to bottom before treating its outputs as final.
- Check that notebook outputs do not expose credentials, personal information, or private local paths.

## Current status

These are the official planned filenames. The notebook files themselves have **not** been created yet. Each owner should create their assigned notebook using the exact filename when that stage begins.
