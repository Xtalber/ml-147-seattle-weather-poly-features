# Seattle Meteorological — Polynomial Feature Interaction

Climate & Weather: Degree-2 interaction feature expansion with L2 regularization on the Seattle Meteorological dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`HistGradientBoosting`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.2867, f1=0.2808 |
| RandomForest | accuracy=0.2696, f1=0.2659 |
| ExtraTrees | accuracy=0.2696, f1=0.2656 |
| HistGradientBoosting | accuracy=0.2935, f1=0.2891 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-10-26`) represent a synthetic retrospective demonstration timeline.
