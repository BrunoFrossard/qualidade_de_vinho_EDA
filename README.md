# Wine Quality Classification — Red Wine (UCI)

A binary classification study on the UCI Wine Quality (red) dataset: predicting whether a wine scores 6 or above from its physicochemical properties alone, with no human taster involved.

This started as a graded university assignment — a notebook seeded with deliberate bugs and gaps to diagnose and fix, covering the full pipeline from loading to ROC-AUC.

## Dataset

[UCI Wine Quality — red](https://archive.ics.uci.edu/ml/datasets/wine+quality) · 1,599 samples × 12 columns, 11 physicochemical features, quality scored 0–10.

## Pipeline

**Cleaning.** 240 duplicate rows removed (1,599 → 1,359). Outliers in `total sulfur dioxide` removed by the IQR rule (Q1 = 22.0, Q3 = 63.0, bounds −39.5 / 124.5), dropping 45 samples → **1,314 remaining**.

**Target.** Quality binarised at ≥ 6: 712 good vs 602 low, i.e. **54.2% positive** — close to balanced, which matters for how the results should be read.

**Split.** 80/20 stratified (1,051 train / 263 test), class proportion preserved at 54.1% / 54.4%.

**Model.** Logistic Regression (`max_iter=1000`) on standardised features.

## Results

| Metric | Value |
|---|---|
| Accuracy | 0.71 |
| F1 (macro) | 0.707 |
| ROC-AUC | 0.765 |

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Low quality | 0.70 | 0.65 | 0.67 | 120 |
| Good quality | 0.72 | 0.76 | 0.74 | 143 |

**Reading the numbers.** Accuracy of 0.71 against a 54% majority class is a real but modest gain over always guessing "good". The asymmetry is more interesting than the headline: recall on low-quality wines is 0.65, so roughly a third of bad wines get waved through as good. For a screening use case that is the expensive error, and it is invisible if you only look at accuracy.

ROC-AUC of 0.765 says the model ranks wines better than it labels them — the ordering carries more signal than the default 0.5 threshold extracts.

## What the assignment was really about

The three seeded bugs were all conceptual rather than syntactic — code that runs fine and produces a wrong answer:

- **Outlier filtering** written with a condition that kept the outliers instead of removing them.
- **Scaler fitted before the train/test split**, leaking test-set statistics into preprocessing.
- **ROC-AUC computed from hard labels** instead of predicted probabilities, which collapses the ROC curve to a single point and makes the metric meaningless.

The exploratory analysis backs the two strongest predictors: `alcohol` correlates positively with quality, `volatile acidity` negatively.

## Known issues / next steps

- The scaler is still fitted on the full feature matrix before splitting. Correct order: split → `fit_transform` on train → `transform` on test.
- Single hold-out split; k-fold cross-validation would give a more stable estimate on 1,314 samples.
- Only one classifier. Tree ensembles are the obvious comparison, since several features interact non-linearly.
- Threshold fixed at 0.5. Given the recall gap on low-quality wines, tuning it against the ROC curve is the cheapest available improvement.

## Running it

```bash
git clone https://github.com/BrunoFrossard/qualidade_de_vinho_EDA.git
cd qualidade_de_vinho_EDA
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook atividade_qualidade_vinho.ipynb
```

## Stack

Python · pandas · scikit-learn · matplotlib · seaborn · Jupyter

---

Bruno Frossard — Computer Engineering, Inteli
[LinkedIn](https://www.linkedin.com/in/bruno-frossardd) · [GitHub](https://github.com/BrunoFrossard)
