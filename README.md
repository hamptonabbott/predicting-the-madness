# Predicting the Madness — NCAA Tournament Model

A machine-learning approach to the NCAA men's basketball tournament: engineer relative team-strength features from regular-season data, compare four classifiers, and evaluate on a real, unseen bracket.

**Result: 50 of 63 games correct (79%) on the 2026 tournament — including both Final Four games and the champion.**

📖 [Case study](https://hamptonabbott.com/projects/predicting-the-madness) · [Technical report](https://hamptonabbott.com/projects/predicting-the-madness-report)

## Approach

- **Features:** relative team-strength metrics engineered from 120K+ games — net efficiency margin, strength of schedule, and seed gap — so each matchup is represented by the *difference* between teams rather than raw stats.
- **Models compared:** Logistic Regression, K-Nearest Neighbors, Random Forest, and XGBoost.
- **Evaluation:** trained on historical seasons, tested on the fully unseen 2026 tournament bracket.

## Results

| Round | Record |
|---|---|
| Full tournament (2026) | 50 / 63 (79%) |
| Final Four | 2 / 2 |
| Championship | Correctly picked the champion |

## Repository structure

```
data/raw/            # Kaggle dataset CSVs (historical tournament and regular-season results)
notebooks/           # march_madness.ipynb — full pipeline: features, training, evaluation
visualizations/      # model comparison, feature importance, confusion matrices, and more
technical_report.md  # methodology and results writeup
portfolio_post.md    # narrative case study
requirements.txt
```

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/march_madness.ipynb
```

## Author

Hampton Abbott — Sports Analytics @ UNC Charlotte · [hamptonabbott.com](https://hamptonabbott.com) · [LinkedIn](https://www.linkedin.com/in/hamptonabbott)
