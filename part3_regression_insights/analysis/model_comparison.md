# Model Comparison

## Overview

Three regression models were built to predict `monthly_sales` for a retail chain. This document compares simple regression models against the final multiple regression model.

---

## Model 1: Simple Regression — Footfall

**Variables:** `monthly_sales` (dep) ~ `footfall` (ind)

| Item | Value |
|------|-------|
| Intercept | 446,410.58 |
| Coefficient | 35.68 |
| R-Squared | 0.7363 |
| P-Value | < 0.001 |
| Significant? | Yes |

**Business Usefulness:** Footfall alone explains 73.6% of monthly sales variation — the strongest single predictor. This is operationally useful: if leadership can track visitor counts, they can roughly estimate expected sales. However, it does not tell us *why* footfall differs or how to improve it.

**Limitations:**
- Ignores marketing investment, discounting, inventory, and regional differences.
- Cannot guide *which levers to pull* to increase sales — only that traffic matters.
- Footfall itself may be driven by factors outside store management control (location, season, region).

---

## Model 2: Simple Regression — Marketing Spend

**Variables:** `monthly_sales` (dep) ~ `marketing_spend` (ind)

| Item | Value |
|------|-------|
| Intercept | 560,777.35 |
| Coefficient | 2.13 |
| R-Squared | 0.1672 |
| P-Value | < 0.001 |
| Significant? | Yes |

**Business Usefulness:** Marketing spend is a significant predictor, but explains only 16.7% of sales variation. The coefficient suggests each $1 in marketing is associated with ~$2.13 in sales — a positive ROI signal, but the relationship is noisy.

**Limitations:**
- Low R² — 83% of variation in sales is not explained by marketing alone.
- Spending more on marketing may yield diminishing returns not visible here.
- Confounded by store type, region, and other factors.

---

## Model 3: Multiple Regression (Final Selected Model)

**Variables:** `monthly_sales` (dep) ~ `footfall` + `marketing_spend` + `avg_discount_pct` + `inventory_availability_pct` + `customer_rating` + `region_North` + `region_South` + `region_West` + `store_High_Street` + `store_Mall` + `store_Residential`

| Item | Value |
|------|-------|
| R-Squared | **0.8320** |
| Adjusted R-Squared | 0.8263 |
| F-Statistic | 138.7 |
| Prob(F-statistic) | 3.15e-112 |
| Observations | 320 |

### Significant Variables (p < 0.05)

| Variable | Coefficient | P-Value | Direction |
|----------|-------------|---------|-----------|
| footfall | 34.00 | < 0.001 | Positive |
| marketing_spend | 1.20 | < 0.001 | Positive |
| inventory_availability_pct | 3,001.80 | < 0.001 | Positive |
| customer_rating | 13,550 | 0.005 | Positive |
| region_South | 18,680 | 0.009 | Positive |
| region_West | 18,110 | 0.004 | Positive |
| store_Residential | −41,880 | < 0.001 | Negative |
| store_High_Street | −23,790 | 0.011 | Negative |

### Statistically Weak Variables (p > 0.05)

| Variable | P-Value | Note |
|----------|---------|------|
| avg_discount_pct | 0.211 | Not significant — discounting does not reliably predict sales |
| region_North | 0.380 | North not significantly different from East |
| store_Mall | 0.187 | Mall not significantly different from Airport stores |
| const (intercept) | 0.054 | Marginally insignificant — baseline when all predictors = 0 |

**Business Usefulness:** This is the most actionable model. It explains 83.2% of sales variation and identifies the specific levers leadership can act on — increasing footfall, marketing investment, inventory availability, and customer satisfaction. It also reveals structural sales differences across regions and store formats.

**Limitations:**
- Condition number = 1.2e+06 — mild multicollinearity may slightly inflate standard errors.
- `avg_discount_pct` is not significant, which could mean discounts are ineffective, or that their effect is masked by correlated variables.
- Only 4 months of data — no seasonal adjustment.
- Regression measures association, not causation. High footfall stores may be inherently better-located, not necessarily benefiting from a specific action.

---

## Summary Comparison Table

| Model | R-Squared | # Predictors | Sig. Predictors | Recommended Use |
|-------|-----------|--------------|----------------|----------------|
| Model 1 (Footfall) | 0.7363 | 1 | 1 | Quick estimate / screening |
| Model 2 (Marketing) | 0.1672 | 1 | 1 | Marketing ROI check |
| **Model 3 (Multiple)** | **0.8320** | **11** | **8** | **Strategic decisions** |

**Winner: Model 3** — highest explanatory power, most business-relevant, identifies multiple actionable drivers.
