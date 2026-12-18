# Fetal Health Classification from CTG Data (ANN course project)

Classifies fetal health (Normal / Suspect / Pathological) from 21 cardiotocography features and compares two MLPs (1×16 and 2×64-32) with a Random Forest baseline, with and without class weighting.

The models predict dataset labels only. They are not clinical diagnostic tools.

## Files
- `fetal_health_ann.ipynb`: all code, results and plots
- `fetal_health.csv`: dataset ([Kaggle](https://www.kaggle.com/datasets/andrewmvd/fetal-health-classification)), place next to the notebook

## Run
```
pip install numpy pandas scikit-learn torch matplotlib seaborn jupyter
jupyter notebook fetal_health_ann.ipynb
```
Run all cells (about 3–5 minutes). Plots go to `figures/`, result tables to `results/`.

## Status
- Done: data cleaning, EDA, leakage-safe splits, Random Forest, MLP-A/MLP-B experiments (10 stratified splits)
- To do: paired model comparison, MLP-C (dropout), Suspect error analysis, limitations, final report