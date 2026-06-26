# Movie Box Office Revenue Predictor

**Machine Learning · Data Science · Python · Random Forest**

---

## Overview

A machine learning model that predicts box office revenue for movies based on production and audience parameters. Includes an interactive CLI interface that classifies predicted revenue into human-readable verdict categories.

## Features

- Predicts box office revenue from key input features
- Compares multiple regression models (Linear Regression vs Random Forest)
- Interactive prediction function: enter parameters → get revenue estimate + verdict
- Full data cleaning and feature engineering pipeline

## Input Features

| Feature | Description |
|---|---|
| `budget` | Production budget (USD) |
| `popularity` | TMDB popularity score |
| `vote_count` | Number of audience votes |
| `vote_average` | Audience rating (0–10) |
| `runtime` | Movie runtime (minutes) |
| `release_month` | Month of release (1–12) |

## Output

- Predicted revenue (USD)
- Verdict category:
  - 🏆 **Blockbuster** — Top-tier revenue
  - ✅ **Hit** — Profitable
  - 🟡 **Decent** — Break-even range
  - ⚠️ **Flop Risk** — Below expectations

## Model Performance

| Model | R² Score |
|---|---|
| Linear Regression | 0.66 |
| **Random Forest Regressor** | **0.71** ✅ |

Random Forest was selected as the final model due to its ability to capture non-linear relationships between budget, popularity, and revenue.

## Project Structure

```
movie-revenue-predictor/
├── README.md
├── notebook/
│   └── movie_revenue_predictor.ipynb   # Full EDA + training notebook
├── models/
│   ├── random_forest_model.pkl         # Saved RF model
│   └── linear_regression_model.pkl     # Saved LR model
├── data/
│   └── tmdb_movies.csv                 # TMDB dataset (cleaned)
└── src/
    └── predict.py                      # Standalone prediction script
```

## How to Run

```bash
# Install dependencies
pip install pandas numpy scikit-learn matplotlib joblib

# Run the prediction interface
python src/predict.py
```

Or open the notebook:
```bash
jupyter notebook notebook/movie_revenue_predictor.ipynb
```

## Sample Prediction

```
Enter budget (USD): 150000000
Enter popularity score: 85.4
Enter vote count: 12000
Enter audience rating (0-10): 7.8
Enter runtime (minutes): 132
Enter release month (1-12): 5

→ Predicted Revenue: $423,500,000
→ Verdict: 🏆 BLOCKBUSTER
```

## Tech Stack

`Python` · `scikit-learn` · `Pandas` · `NumPy` · `Matplotlib` · `Jupyter Notebook` · `joblib`

---

*Part of [Puralasetti Varun's Portfolio](../README.md)*
