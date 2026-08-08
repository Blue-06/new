# Predictive Maintenance Platform — One-Pager

## Pipeline flow

```
Telemetry simulator (rule-based, 2s/machine)
        |
Data quality agent (clean, impute, smooth)
        |
Anomaly agent — IsolationForest (ML)
        |
Prediction agent — XGBoost x2 (ML)
        |
Correlation agent (rule-based SQL match vs. maintenance history)
        |
Explanation agent — GPT-5 (LLM, grounded, wording only)
        |
Prioritization agent (rule-based: risk x criticality x downtime cost)
        |
Workorder agent (rule-based template + GPT-5 wording)
        |
CMMS ticket (mock integration)
```

## ML models — what, and why

| Model | Used for | Why this model |
|---|---|---|
| IsolationForest | Anomaly detection | Unsupervised — flags abnormal behavior without needing labeled failures, so it works even on a newly onboarded machine. Trained only on early-life data so "normal" isn't contaminated by failure examples. |
| XGBoost (binary) | Failure-risk probability | Tree ensembles handle mixed-scale tabular sensor features well, train in seconds on 50k rows, and output calibrated probabilities the priority formula depends on. |
| XGBoost (multiclass) | Failure-mode signature | Same reasoning as above; predicts *which* failure mode, driving historical correlation lookup and work-order templates. |

Trees were chosen over deep learning: better fit for tabular data at this scale, faster to train, and easier to explain (feeds the driver-ranking explainability feature).

## LLM — what, and why

**GPT-5**, via the TCS GenAI Lab gateway, used in exactly two places — **wording only, never facts or decisions**:
- Root-cause narrative (explanation agent)
- Work-order description (workorder agent)

Rules/ML decide *what* happened; GPT-5 only phrases it in plain English. Both call sites fall back to a deterministic template if the LLM is unreachable, so the pipeline never breaks.

## Success criteria evaluation

| Criterion | Status | Measurement |
|---|---|---|
| Predictive accuracy | Measured | 96.6% accuracy / 95.9% F1 (failure risk), 79.3% accuracy (failure mode) on held-out 20% test split |
| Reduction in downtime | Partial | Proxy estimate only (severity x downtime cost x 4hrs) — no real before/after baseline |
| User adoption rate | Not implemented | Built once, then reverted per request |
