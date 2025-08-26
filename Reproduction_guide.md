# Reproduction Guide

## Environment
```
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Notebook
Open and run all cells in:
```
notebooks/rwe_mini_cohort.ipynb
```

## Outputs
- `outputs/odds_ratios.csv`
- `outputs/fit_summary.json`
- `figures/roc_curve.png`
- `figures/or_bars.png`

## Tests
```
pytest -q
```
All tests should **PASS**.
