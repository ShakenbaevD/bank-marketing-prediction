# Bank marketing prediction

**If a call centre can reach only 10% of its list, whom should it call?** I ranked clients by their likelihood of accepting a term deposit offer, using only information available before the call.

[Open the notebook](shakenbayev_task3.ipynb) · [Read the evaluation](REPORT.md) · [Inspect predictions](predictions.csv)

## Results at a 10% contact budget

On a holdout of **6,588 clients**, the model ranked 330 of 742 subscribers in the first 659 places. Randomly selecting the same number of clients would yield about 74 subscribers on average.

| Metric | Holdout result |
| --- | ---: |
| Subscription rate across all clients | 11.26% |
| Precision among 659 selected clients | 50.08% |
| Recall among 742 subscribers | 44.47% |
| Lift over random selection | 4.45× |
| ROC AUC | 0.7901 |
| Average precision | 0.4581 |

The ranking concentrates likely subscribers, but the contact limit still leaves **412 subscribers** outside the shortlist. This is a prediction exercise. It does not estimate whether a call caused someone to subscribe.

## Modeling decisions

1. **Avoid leakage.** I excluded call duration, which becomes known only after the conversation, and the row identifier.
2. **Select a model.** I reserved 20% of the labeled data, then compared logistic regression, k-nearest neighbors and random forests using five stratified folds on the remaining data. Each fold fitted its own preprocessing pipeline.
3. **Evaluate once.** I scored the selected random forest on the holdout before refitting it on all 32,940 labeled rows. The separate 8,236-row test file has no labels.

## Run the notebook

Use Python 3.12 in a fresh virtual environment. From the repository root, run

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab
```

Run all cells in `shakenbayev_task3.ipynb` in order. The last cell writes `model.joblib` and `predictions.csv`. Each prediction includes the client ID, shortlist flag and score. The shortlist contains 824 clients in the unlabeled test file.

*Machine learning coursework at Narxoz University · Diyar Shakenbayev*

## The data

The files are derived from `bank-additional-full.csv` of the **Bank Marketing** dataset from the UCI Machine Learning
Repository, licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

> Moro, S., Rita, P., & Cortez, P. (2014). Bank Marketing [Dataset]. UCI Machine Learning Repository.
> https://doi.org/10.24432/C5K306

Original paper — Moro, S., Cortez, P. & Rita, P. (2014), *A Data-Driven Approach to Predict the Success of Bank
Telemarketing*, Decision Support Systems, https://doi.org/10.1016/j.dss.2014.03.001

**Course dataset preparation**

The course authors removed 12 exact duplicates and split the remaining rows at random
(stratified on `y`, fixed seed) into 80 % `train.csv` and 20 % `test.csv`. They added a shuffled integer `id` as the
first column and removed `y` and `duration` from `test.csv`. The `unknown` values, the
`pdays = 999` value and the column names are as in the source.

This is a teaching dataset, not evidence about real banks or clients.
