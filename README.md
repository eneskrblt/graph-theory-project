# Legal Graph Analysis — Statute Recommendation & Outcome Prediction with GNNs

A Graph Neural Network system over Turkish Yargıtay (Supreme Court) decisions that performs two legal-AI tasks:

1. **Statute recommendation** — given a petition (plaintiff arguments), recommend the most relevant statutes to cite.
2. **Outcome prediction** — predict whether the court will ONAMA (affirm) or BOZMA (reverse) the lower-court decision.

Cases are represented as a heterogeneous graph and encoded with **BERTurk-Legal** embeddings; three GNN architectures (HGT, GAT, HAN) are compared.

## Dataset
| Metric | Value |
|---|---|
| Parsed cases | 2,481 |
| Valid for outcome prediction | 699 (ONAMA/BOZMA) |
| Valid for statute recommendation | 2,260 |
| Unique statutes | 298 |
| Chambers | 28 |
| Total statute citations | 4,880 |

## Results
**Outcome prediction (ONAMA vs BOZMA)**

| Model | Accuracy | F1 |
|---|---|---|
| **HGT** | **0.719** | **0.713** |
| GAT | 0.662 | 0.527 |
| HAN | 0.662 | 0.527 |

**Statute recommendation**

| Model | P@5 | R@5 | P@10 | R@10 | MRR |
|---|---|---|---|---|---|
| **HGT** | **0.110** | **0.462** | **0.081** | **0.682** | **0.325** |
| GAT | 0.110 | 0.462 | 0.070 | 0.589 | 0.318 |
| HAN | 0.066 | 0.288 | 0.068 | 0.565 | 0.231 |

The **Heterogeneous Graph Transformer (HGT)** wins on both tasks: ~0.71 F1 on outcome prediction and ~0.68 Recall@10 on statute recommendation (about 68% of correct statutes appear in the top-10).

## Repository
```
src/                 GNN models, parsing, prediction, schema, visualization
lib/                 vis-network assets for interactive graph visualization
analyze_pipeline.py  end-to-end analysis pipeline
analysis.ipynb       experiments and result tables
results/             evaluation reports + visualizations + knowledge_graph.html
data/parsed_all.json processed dataset (raw scrape excluded for size)
```

## Run
```bash
pip install -r requirements.txt
python analyze_pipeline.py        # or open analysis.ipynb
```

> Raw scraped decisions (`data/raw/`) are excluded for size; the processed `data/parsed_all.json` is included so the analysis is reproducible.

## Author
**Enes Karabulut** — Graph Theory term project, BS in Artificial Intelligence & Data Science Engineering, Istanbul Technical University.
