# Wine Quality Classification

A machine learning study that predicts wine quality from physicochemical properties. It started as a classroom exercise and I extended it into a fuller analysis — comparing several classifiers, handling the class imbalance in the dataset, and interpreting which chemical features actually drive quality scores.

## The problem

Wine quality is normally assessed by human tasters: slow, expensive and subjective. The question here is whether measurable physicochemical properties — acidity, residual sugar, alcohol, sulphates and so on — carry enough signal to predict a quality rating without a taster.

The interesting difficulty isn't the model. It's the data: quality scores cluster heavily around the middle values, so a classifier that ignores the rare excellent and poor wines can still post a high accuracy while being useless for the only cases anyone cares about.

## Dataset

[UCI Wine Quality dataset / <substitua pela fonte real>] — [N] samples, [N] physicochemical features, quality rated [escala].

## Approach

1. **Exploratory analysis** — feature distributions, correlation with the target, and the extent of the class imbalance.
2. **Preprocessing** — [tratamento de outliers / normalização / técnica de balanceamento usada].
3. **Modelling** — trained and compared [modelos usados, ex.: Logistic Regression, Random Forest, Gradient Boosting].
4. **Evaluation** — [métricas usadas]. Accuracy alone is misleading on this dataset, so the comparison focuses on [métrica escolhida] per class.
5. **Interpretation** — feature importance to identify which properties most influence the prediction.

## Results

| Model | [Métrica] | [Métrica] |
|---|---|---|
| [modelo] | [valor] | [valor] |
| [modelo] | [valor] | [valor] |

**Main takeaway:** [o achado principal — ex.: alcohol e volatile acidity dominam a previsão; o ganho real veio do balanceamento, não da troca de modelo].

## How I used Claude

The original classroom version was a single notebook: load the data, fit one model, print the accuracy. I used Claude to push it past that.

Where it actually helped:

- **Challenging the evaluation.** My first version reported accuracy on an imbalanced dataset. Claude pushed back on that framing and walked me through why per-class metrics tell a different story here — which changed the conclusion of the project, not just its presentation.
- **Widening the model comparison.** Instead of settling on the first classifier that worked, I worked through the trade-offs between [modelos] and why one suits this data shape better.
- **Reviewing the code.** Catching leakage between train and test preprocessing, and tightening the notebook structure so it reads as an argument rather than a sequence of cells.

What I took from it: the model was never the hard part. Framing the problem correctly was, and that's where an LLM is most useful — as something that questions your setup, not something that writes your code.

## Running it

```bash
git clone https://github.com/BrunoFrossard/[repo].git
cd [repo]
pip install -r requirements.txt
jupyter notebook [notebook].ipynb
```

## Stack

Python · pandas · scikit-learn · matplotlib / seaborn · Jupyter Notebook

---

Bruno Frossard — Computer Engineering, Inteli
[LinkedIn](https://www.linkedin.com/in/bruno-frossardd) · [GitHub](https://github.com/BrunoFrossard)
