# 📉 Telco Customer Churn Prediction

> 26% of customers are leaving. This project finds out exactly who, why, and what a retention team should do about it.

---

## What This Is

End-to-end churn analysis on 7,000+ telecom customers using Python and Scikit-learn. Covers exploratory analysis, feature engineering, and a head-to-head comparison of Logistic Regression vs. Random Forest — then translates the model output into an actual business recommendation.

---

## Key Findings

- **Month-to-month customers churn at ~42%** — nearly 3× the rate of customers on annual plans
- **The first 12 months are the danger zone** — churn drops sharply after year one and barely exists after year two
- **Fiber optic users pay more and churn more** — a price-value mismatch that's worth a dedicated retention play
- **One high-risk segment** (new, month-to-month, paying $65+/mo) churns at **2×+ the average rate** and is the single highest-ROI retention target

---

## Model Results

| Model | Accuracy | ROC-AUC |
|---|---|---|
| Logistic Regression | ~80% | ~0.84 |
| Random Forest | ~80% | ~0.83 |

Both models perform comparably. Logistic Regression is preferred for production — it's faster, fully interpretable, and its coefficients tell you *exactly* which factors drive churn without a black box.

---

## Repo Structure

```
├── churn_analysis.ipynb        # Full analysis notebook
├── WA_Fn-UseC_-Telco-Customer-Churn.csv  # Dataset (add this yourself — see below)
├── churn_overview.png          # EDA chart: where customers leave
├── charges_internet.png        # EDA chart: charges & internet service
├── model_comparison.png        # ROC curves & accuracy comparison
├── feature_importance.png      # Top 12 churn drivers
└── README.md
```

---

## How to Run

**Step 1** — Download the dataset from [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) and place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in this folder

**Step 2** — Install dependencies
```bash
pip install pandas numpy scikit-learn matplotlib seaborn notebook
```

**Step 3** — Open the notebook and run all cells
```bash
jupyter notebook churn_analysis.ipynb
```

---

## Tech Stack

`Python` · `Pandas` · `Scikit-learn` · `Matplotlib` · `Seaborn`

---

## Dataset

IBM Telco Customer Churn — 7,043 customers, 21 features covering contract type, tenure, services subscribed, payment method, and monthly charges. Available free on [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).
