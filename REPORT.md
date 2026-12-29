# Evaluating a bank marketing shortlist

[Project overview](README.md) · [Notebook, stages 6–8](shakenbayev_task3.ipynb)

## Decision rule

The team can contact one in ten clients. Sort the predicted scores in descending order and select the first 10%, rounding the number of contacts up. A fixed probability cutoff would give a different list size each time the score distribution changed.

The selected random forest used 200 trees, a maximum depth of 12, a minimum of five observations per leaf and no class weighting. Development cross-validation gave a mean ROC AUC of 0.8025. The held-out score was 0.7901.

## Where the 659 calls would go

| Holdout group | Subscribed | Did not subscribe | Total |
| --- | ---: | ---: | ---: |
| Selected | 330 | 329 | 659 |
| Outside the shortlist | 412 | 5,517 | 5,929 |
| Total | 742 | 5,846 | 6,588 |

**Precision** answers how many contacts were subscribers. Of 659 selected clients, 330 subscribed (50.08%).

**Recall** answers how much of the opportunity the list captures. Of 742 subscribers, 330 were selected (44.47%).

**Lift** compares the selected group's subscription rate with the population rate. Dividing 50.08% by 11.26% gives approximately 4.45. These are historical outcomes. The gap cannot establish the incremental effect of calling.

## What to check before using the ranking

The random split mixes clients from the same economic periods. Features such as employment and interest rates may partly identify those periods. A campaign in a later year could produce different results. I would test on a later period first, then compare the ranking with the existing selection process in a randomized pilot at the same contact budget.
