# Models

This directory stores exported model artifacts produced by the Spark ML workflow, if export is required.

## Planned contents

- Trained model or pipeline artifacts.
- Supporting metadata needed to identify the model version and its input features.

## Rules

- Record the training data version, feature list, split dates, Spark version, and relevant parameters.
- Do not commit large artifacts if they exceed GitHub's practical limits; use the team's approved storage and document the location.
- Never store credentials or private information here.
- Keep model development and evaluation details in [Analysis and Modeling](../docs/04_Analysis_and_Modeling.md) and [Results and Conclusions](../docs/06_Results_and_Conclusions.md).

No trained model artifacts have been added yet.
