# Data Directory

This directory stores project datasets.

## Structure

- `raw/`: original BTS files exactly as downloaded. Do not modify these files.
- `processed/`: cleaned and transformed datasets produced by the PySpark workflow.

## Data handling rules

- Keep the original source and extraction details in [dataset documentation](../docs/02_Dataset_Documentation.md).
- Never overwrite raw data during cleaning.
- Record the processing notebook, date, and dataset version for each processed output.
- Do not commit large datasets or restricted/private data to GitHub. Share approved data through the team's agreed storage location and document the path here.
- Do not upload credentials or personal information.

Dataset contents and file formats: **Pending confirmation**.
