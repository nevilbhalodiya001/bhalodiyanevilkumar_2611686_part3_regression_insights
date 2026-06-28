# Model Equations

## Dummy Variable Approach

Before running the multiple regression, categorical variables were converted to dummy (binary) variables. This allows regression to measure the effect of being in a particular category *relative to a reference category*.

### Region Dummies (Reference Category: East)

| Dummy Variable | Value = 1 when | Reference |
|---------------|---------------|-----------|
| region_North | Store is in North region | East (excluded) |
| region_South | Store is in South region | East (excluded) |
| region_West | Store is in West region | East (excluded) |

**Why East?** East has the highest number of observations (104) and serves as a stable baseline.

### Store Type Dummies (Reference Category: Airport)

| Dummy Variable | Value = 1 when | Reference |
|---------------|---------------|-----------|
| store_High_Street | Store is a High Street store | Airport (excluded) |
| store_Mall | Store is a Mall store | Airport (excluded) |
| store_Residential | Store is a Residential store | Airport (excluded) |

**Why Airport?** Airport stores have the fewest observations (28) but the highest average sales baseline, making them a natural high-performance reference point.

**Important:** Using all categories simultaneously (e.g., East + North + South + West) would cause perfect multicollinearity — the "dummy variable trap." We always exclude one category per group, which becomes the reference. All coefficients are interpreted *relative to that reference*.

---

## Simple Regression Equations

### Model 1: Footfall → Monthly Sales

```
monthly_sales = 446,410.58 + 35.68 × footfall
```

**Interpretation:**
- **Intercept (446,410.58):** A store with zero footfall would be predicted to have $446,411 in monthly sales (theoretical baseline, not practically meaningful).
- **Coefficient (35.68):** Each additional customer visiting the store is associated with approximately **$35.68 more** in monthly sales.
- **R² = 0.7363** — Footfall alone explains 73.6% of the variation in monthly sales. This is an exceptionally strong single predictor.
- **p < 0.001** — Highly statistically significant.

**Business language:** "Stores with higher foot traffic significantly outperform those with fewer visitors. Driving one more customer into a store is associated with about $36 more in monthly sales."

---

### Model 2: Marketing Spend → Monthly Sales

```
monthly_sales = 560,777.35 + 2.13 × marketing_spend
```

**Interpretation:**
- **Intercept (560,777.35):** Baseline predicted sales with zero marketing spend.
- **Coefficient (2.13):** Each additional **$1 spent on marketing** is associated with approximately **$2.13 more** in monthly sales.
- **R² = 0.1672** — Marketing spend alone explains only 16.7% of sales variation. Significant but limited.
- **p < 0.001** — Statistically significant.

**Business language:** "Marketing investment is positively associated with sales — roughly $2 in sales for every $1 spent. However, marketing alone is not the main driver; other factors account for most of the variation."

---

## Multiple Regression Equation (Final Model)

```
monthly_sales = 92,120
              + 1.20 × marketing_spend
              + 34.00 × footfall
              − 45,740 × avg_discount_pct
              + 3,001.80 × inventory_availability_pct
              + 13,550 × customer_rating
              + 6,185 × region_North
              + 18,680 × region_South
              + 18,110 × region_West
              − 23,790 × store_High_Street
              − 12,780 × store_Mall
              − 41,880 × store_Residential
```

### Coefficient Explanations

| Variable | Coefficient | Significant? | Business Meaning |
|----------|-------------|-------------|-----------------|
| **Intercept** | 92,120 | No (p=0.054) | Baseline predicted sales when all predictors are zero. Theoretical — not directly actionable. |
| **marketing_spend** | +1.20 | Yes (p<0.001) | Each additional $1 in marketing spend is associated with $1.20 more in monthly sales, holding other factors constant. |
| **footfall** | +34.00 | Yes (p<0.001) | Each additional store visitor is associated with $34.00 more in monthly sales. The most impactful numerical predictor. |
| **avg_discount_pct** | −45,740 | No (p=0.211) | Higher discounts are associated with lower sales, but this effect is not statistically significant. Discounting does not appear to reliably drive sales in this dataset. |
| **inventory_availability_pct** | +3,001.80 | Yes (p<0.001) | Each 1 percentage point increase in inventory availability is associated with $3,002 more in monthly sales. Stocking shelves drives revenue. |
| **customer_rating** | +13,550 | Yes (p=0.005) | A 1-point increase in customer rating is associated with $13,550 more in monthly sales. Customer satisfaction is a strong lever. |
| **region_North** | +6,185 | No (p=0.380) | North stores are estimated to earn $6,185 more than East stores, but this difference is not statistically significant. |
| **region_South** | +18,680 | Yes (p=0.009) | South stores earn approximately $18,680 more per month than East stores, all else equal. |
| **region_West** | +18,110 | Yes (p=0.004) | West stores earn approximately $18,110 more per month than East stores, all else equal. |
| **store_High_Street** | −23,790 | Yes (p=0.011) | High Street stores earn approximately $23,790 less per month than Airport stores, all else equal. |
| **store_Mall** | −12,780 | No (p=0.187) | Mall stores earn approximately $12,780 less than Airport stores, but this is not statistically significant. |
| **store_Residential** | −41,880 | Yes (p<0.001) | Residential stores earn approximately $41,880 less per month than Airport stores. The largest structural disadvantage in the model. |

---

## Final Model Selected

**Selected: Model 3 — Multiple Regression**

**Reason for selection:**
- **Highest R² (0.832):** Explains 83.2% of variation in monthly sales vs. 73.6% for the best simple regression.
- **Most actionable:** Identifies multiple specific levers leadership can address (footfall, inventory, customer satisfaction, marketing).
- **Includes structural effects:** Captures real regional and store-format differences that single-variable models cannot.
- **Statistically robust:** F-statistic = 138.7, p < 0.001 — the overall model is highly significant.

The simple regressions (Models 1 and 2) remain useful for quick screening and single-metric communication, but the multiple regression is the appropriate model for strategic business decisions.
