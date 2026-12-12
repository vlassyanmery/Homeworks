# Telco Customer Churn: Survival Analysis and CLV

Homework 3 (Survival Analysis).

## Goal
Understand which factors affect subscriber churn risk, estimate customer lifetime value (CLV), and size an annual retention budget.

## Dataset
`telco.csv`: 1,000 telecom subscribers with demographics, service type and tenure. `tenure` is the duration in months and `churn` is the event (27.4% churned; the rest are censored).

## Methods
- Accelerated Failure Time (AFT) models: Weibull, LogNormal, LogLogistic (all distributions available in `lifelines`), compared by AIC, BIC, concordance and distance from the Kaplan-Meier curve
- Final model: LogNormal AFT, keeping only significant features
- CLV: discounted sum of expected monthly margin weighted by each customer's predicted survival probability (36-month horizon, 10% annual discount rate, assumed margin)
- Retention budget: 12-month conditional churn probability for active customers multiplied by remaining CLV

## Main findings
- LogNormal fit best (lowest AIC/BIC). Internet and voice customers churn sooner, while higher service tiers, being married, older age, longer time at address and higher income are linked to longer tenure.
- CLV is lowest for customers under 30, and for Basic service, internet and unmarried customers.
- About 72 of 726 active customers are expected to churn within a year (about 175K CLV at risk). Targeting the highest-risk quartile suggests a budget of roughly 17K per year at a 20% save rate.

## How to run
1. Open `telco_survival_analysis.ipynb` in Google Colab (or Jupyter).
2. Install dependencies: `pip install -r requirements.txt`
3. Run all cells. The data is loaded directly from this repository.

## Files
- `telco_survival_analysis.ipynb`: code, results and report
- `telco.csv`: dataset
- `requirements.txt`: Python dependencies
