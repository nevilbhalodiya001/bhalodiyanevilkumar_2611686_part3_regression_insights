# Part 3 — Regression Insights: Retail Chain Sales Analysis

## Business Problem Summary

A retail chain leadership team wants to understand which factors are driving monthly sales performance across stores. They are evaluating business actions such as increasing marketing spend, improving inventory availability, changing discounting strategy, reallocating staff, and prioritizing certain store types or regions. This analysis uses regression modelling to identify the strongest predictors of monthly sales and provide evidence-based recommendations.

---

## Dataset Description

**File:** `data/business_regression_data.xlsx`  
**Rows:** 320 observations (80 stores × 4 months: Jan–Apr 2025)  
**Columns:** 14 variables

| Column | Type | Notes |
|--------|------|-------|
| store_id | Categorical | Unique store identifier |
| month | Date | Jan–Apr 2025 |
| region | Categorical | East, North, South, West |
| store_type | Categorical | Airport, High Street, Mall, Residential |
| marketing_spend | Numeric | Monthly marketing spend ($) |
| footfall | Numeric | Monthly visitor count |
| avg_discount_pct | Numeric | Average discount percentage |
| staff_count | Numeric | Number of staff |
| inventory_availability_pct | Numeric | % of inventory in stock |
| competitor_distance_km | Numeric | Distance to nearest competitor (6 NAs → filled with mean) |
| holiday_flag | Binary | 1 = holiday month |
| customer_rating | Numeric | Average customer rating (8 NAs → filled with mean) |
| monthly_sales | Numeric | **Dependent variable** — monthly sales ($) |
| monthly_profit | Numeric | Monthly profit (not used in regression) |

---

## Dependent and Independent Variables

**Dependent Variable:** `monthly_sales`

**Independent Variables Used in Regression:**
- Numerical: `marketing_spend`, `footfall`, `avg_discount_pct`, `inventory_availability_pct`, `customer_rating`
- Dummy (from `region`): `region_North`, `region_South`, `region_West` *(reference: East)*
- Dummy (from `store_type`): `store_High_Street`, `store_Mall`, `store_Residential` *(reference: Airport)*

**Variables not used in final regression:**
- `store_id`, `month` — identifiers/time labels
- `staff_count` — correlated with footfall, removed to reduce redundancy
- `holiday_flag` — binary flag with limited variation across 4-month window
- `monthly_profit` — outcome variable, not a predictor
- `competitor_distance_km` — weak theoretical link; not significant in preliminary tests

---

## Regression Approach

1. **Simple regressions** were run first for 5 numerical predictors individually against `monthly_sales` to screen predictors.
2. **Dummy variables** were created for `region` (reference: East) and `store_type` (reference: Airport).
3. **Multiple regression** was run with 11 predictors (5 numerical + 6 dummies) using OLS.
4. **Residuals** were computed to identify stores the model over- or under-predicts.

---

## Dummy Variable Approach

- **Region:** East is the reference category (most observations: 104). Dummies created for North, South, West.
- **Store Type:** Airport is the reference category (fewest: 28, but highest sales baseline). Dummies created for High Street, Mall, Residential.
- The reference category is excluded to avoid the dummy variable trap (perfect multicollinearity).

---

## Model Comparison Summary

| Model | R-Squared | Key Predictors |
|-------|-----------|---------------|
| Simple: Footfall | 0.7363 | footfall |
| Simple: Marketing Spend | 0.1672 | marketing_spend |
| **Multiple Regression (Final)** | **0.8320** | footfall, marketing_spend, inventory_availability_pct, customer_rating, region dummies, store_type dummies |

---

## Final Model Selected

**Multiple Regression Model** (analysis/regression_workbook.xlsx — "Multiple Regression" sheet)

**Reason:** R² = 0.832, meaning the model explains 83.2% of the variation in monthly sales. All key predictors are statistically significant and business-interpretable. The multiple regression captures both numerical drivers and structural differences across regions and store formats.

---

## Business Recommendation

**Priority actions for leadership:**

1. **Drive footfall first** — the single most powerful predictor. Each additional customer is worth ~$34 in monthly sales.
2. **Invest in inventory availability** — each 1% improvement adds ~$3,000 in monthly sales.
3. **Improve customer ratings** — a 1-point rating increase is associated with ~$13,550 more in monthly sales.
4. **Continue targeted marketing spend** — each $1 in marketing is associated with ~$1.20 in sales.
5. **Regional differences are real** — South and West stores outperform East by ~$18,000/month (controlling for other factors).
6. **Residential stores underperform** — ~$41,880 less than Airport stores; may warrant different strategy or format.

---

## Assumptions and Limitations

- Regression shows **association, not causation** — e.g., high footfall may be driven by good location, not something leadership can directly control.
- Data covers only **4 months** — seasonality and longer trends not captured.
- Missing values in `competitor_distance_km` (6) and `customer_rating` (8) were imputed with column means.
- `avg_discount_pct` was **not significant** — discounting strategy does not appear to strongly drive sales in this dataset.
- The model has a condition number of 1.2e+06, suggesting mild multicollinearity between some predictors.

---

## Screenshots Included

| File | Contents |
|------|----------|
| `screenshots/simple_regression_output.png` | Simple regression table (footfall model) |
| `screenshots/multiple_regression_output.png` | Multiple regression coefficient table |
| `screenshots/residuals_preview.png` | Predicted vs actual with residuals |
| `screenshots/model_comparison_preview.png` | Model comparison table |
