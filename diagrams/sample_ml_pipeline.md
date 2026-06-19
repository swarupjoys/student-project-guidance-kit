# Sample ML Pipeline

```mermaid
flowchart LR
    A[Data Source] --> B[Data Collection]
    B --> C[Data Cleaning]
    C --> D[Feature Engineering]
    D --> E[Train Baseline Model]
    E --> F[Train Improved Model]
    F --> G[Model Evaluation]
    G --> H[Prediction / Recommendation]
    H --> I[Dashboard or Report]
    G --> J[Error Analysis]
    J --> D
```

## Explanation

This diagram shows a common machine learning project flow. The project starts with data collection and cleaning, then moves to feature engineering, model training, evaluation, prediction, and final dashboard/report. Error analysis should be used to improve features or model selection.
