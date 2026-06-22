# GNN Experiment Results

Embedding Model: **berturk-legal**

## Outcome Prediction (ONAMA vs BOZMA)

| Model | Accuracy | F1 | Precision | Recall |
|-------|----------|-----|-----------|--------|
| GAT | 0.6619 | 0.5272 | 0.4381 | 0.6619 |
| HAN | 0.6619 | 0.5272 | 0.4381 | 0.6619 |
| HGT | 0.7194 | 0.7133 | 0.7110 | 0.7194 |

## Statute Recommendation

| Model | P@5 | R@5 | P@10 | R@10 | MRR |
|-------|-----|-----|------|------|-----|
| GAT | 0.1099 | 0.4621 | 0.0703 | 0.5885 | 0.3180 |
| HAN | 0.0659 | 0.2875 | 0.0678 | 0.5647 | 0.2305 |
| HGT | 0.1099 | 0.4621 | 0.0813 | 0.6819 | 0.3247 |