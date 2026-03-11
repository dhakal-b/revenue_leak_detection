# Revenue Leak Detection Engine
*Identifying hidden revenue loss patterns before they appear in the P&L*

---

## What This Is

A transaction-level revenue audit of the Brazilian Olist e-commerce dataset (99,441 orders, R$ 13.6M GMV). Instead of predicting churn or forecasting sales, this project asks: **where is the business silently losing money?**

Five distinct leak pools were identified. A machine learning model scored every transaction by leakage probability and attached a projected dollar value. Total model-estimated leakage: **R$ 2,047,827 — 15.62% of GMV**.

---

## Dataset

Brazilian Olist E-Commerce — [Kaggle link](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

Download the dataset and place all CSV files in the project root before running the notebook.

---

## Structure

```
├── mero_REVLEAK.ipynb       # Main analysis notebook
├── revenue_leak.db          # SQLite database (auto-generated on first run)
├── requirements.txt
└── README.md
```

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook mero_REVLEAK.ipynb
```

Run all cells top to bottom. The SQLite database is created automatically on first run.

---

## Key Findings

| Leak Pool | Description | R$ Exposure |
|-----------|-------------|-------------|
| #1 | Cancellations + unavailable orders | 97,242 |
| #2 | Low satisfaction orders (1–2 star) | 2,256,201 |
| #3 | Late delivered orders | 985,924 |
| #4 | Freight ≥ 50% of product price | 569,083 |
| #5 | Bottom 50% seller base drag | 437,318 |
| **Model estimate** | **Probability-weighted total** | **2,047,827** |

---

## Tools

- Python, pandas, numpy
- SQLite, SQL window functions and CTEs
- scikit-learn (Random Forest)
- Jupyter Notebook
