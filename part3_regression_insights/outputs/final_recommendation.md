# Final Business Recommendation

## Context

This analysis was conducted for the leadership team of a retail chain to identify which factors most strongly drive monthly sales performance across stores, using regression analysis on 320 store-month observations (80 stores, Jan–Apr 2025).

---

## 1. Which Factors Appear Most Strongly Associated with Monthly Sales?

Based on the multiple regression model (R² = 0.832), the following factors are statistically significant and positively associated with higher monthly sales:

| Rank | Factor | Association Strength |
|------|--------|---------------------|
| 1 | **Footfall (customer visits)** | Very strong — each visitor ≈ +$34 in sales |
| 2 | **Store type (Residential vs Airport)** | High — Residential stores earn ~$41,880 less/month |
| 3 | **Customer rating** | Strong — each 1-point rating increase ≈ +$13,550/month |
| 4 | **Regional location (South/West vs East)** | Moderate — South/West earn ~$18,000 more than East |
| 5 | **Inventory availability** | Moderate — each 1% improvement ≈ +$3,002/month |
| 6 | **Marketing spend** | Moderate — each $1 spent ≈ +$1.20 in sales |

**Average discounting was NOT a significant predictor** (p = 0.211). Higher discount levels do not reliably drive sales in this dataset.

---

## 2. Which Variables Should Leadership Focus On?

**Focus on these:**

- **Footfall / foot traffic** — The single most powerful predictor. Strategies to increase customer visits (in-store events, loyalty programmes, local partnerships, digital advertising driving store visits) have the most direct impact on sales.
- **Inventory availability** — Significant and actionable. A 10% improvement in stock availability is associated with ~$30,020 more in monthly sales per store. Operational excellence in supply chain has direct revenue impact.
- **Customer ratings** — A 1-point improvement in average customer rating is worth ~$13,550/month. Staff training, service quality, and store ambience improvements have measurable revenue value.
- **Marketing spend** — Positive but modest ROI at $1.20 per $1 spent (in this model). Useful for maintaining baseline demand. Incremental ROI should be evaluated carefully before large increases.

---

## 3. Which Variables Should NOT Be Over-Interpreted?

- **Average discount percentage** — Not significant (p = 0.211). The data does not support discounting as a reliable sales driver. Leadership should not assume that deeper discounts will increase revenue — they may simply erode margin.
- **Region (North vs East)** — Not statistically significant (p = 0.380). The North-East difference could be noise; avoid making major regional allocation decisions based on this finding alone.
- **Store type (Mall vs Airport)** — Not statistically significant (p = 0.187). Mall stores are lower than Airport but the evidence is weak.
- **Staff count** — Not included in the final model due to correlation with footfall. Its independent effect could not be cleanly measured.

---

## 4. What Business Actions Would We Recommend?

### Immediate Actions (High Confidence)

1. **Drive footfall through targeted local campaigns.** Given that each additional customer visit is worth ~$34 in sales, even a 5% increase in footfall across 80 stores could yield ~$8.7M in additional annual sales (rough estimate).

2. **Improve inventory availability.** Audit stores with low inventory_availability_pct scores. Fixing supply chain gaps at 10 underperforming stores by 10 percentage points could add ~$3M/year in sales.

3. **Invest in customer experience.** Structured customer satisfaction programmes — staff training, complaint resolution, store presentation — are worth prioritising given the $13,550/month per rating-point association.

### Medium-Term Actions (Moderate Confidence)

4. **Review Residential store strategy.** Residential stores earn ~$41,880 less per month than Airport stores (controlling for all other factors). This is a structural deficit. Leadership should evaluate whether to reformat, downsize, or divest underperforming Residential locations.

5. **Allocate marketing resources selectively.** Marketing ROI in this model is positive but modest. Stores with high footfall potential and strong inventory availability may respond better to marketing. Avoid blanket increases without store-level analysis.

6. **Investigate South and West store advantages.** These regions significantly outperform East by ~$18,000/month. Understanding what drives this — local demographics, store management culture, competitor density — could inform store opening strategy.

---

## 5. What Risks or Limitations Should Leadership Keep in Mind?

- **Small time window:** Four months of data cannot capture seasonal effects, which are critical in retail. The model should be re-run on a full year of data before major investment decisions.
- **No causality proven:** All associations in regression are correlational. Stores with high footfall may be in better locations inherently — we cannot simply "increase" footfall through marketing alone and expect the same coefficient to hold.
- **Imputed missing values:** 14 records (6 + 8) had missing values and were filled with column means. This is a standard practice but slightly understates uncertainty.
- **Discount finding is counterintuitive:** The finding that discounts do not drive sales could mean discounts are already well-targeted, or that the volume increase is offset by basket-size effects not visible at this aggregation level. This warrants deeper analysis before eliminating discount programmes.
- **Residuals show unexplained variation:** The model's largest errors exceed $100,000. Some stores clearly have advantages or disadvantages not captured by the current variables (store age, local competition density, manager tenure, etc.).

---

## 6. Why Does Regression Show Association but Not Automatically Prove Causation?

Regression tells us that two variables **move together**, but it cannot establish *why* they move together. For example:

- Stores with higher **footfall** have higher sales — but footfall may be driven by the store's location near a train station, not by anything management did. Increasing marketing spend to raise footfall may work — or it may not, if footfall is primarily location-driven.
- Stores with higher **customer ratings** have higher sales — but this could be because high-sales stores are newer, better-stocked, and attract more satisfied customers anyway. Improving a struggling store's rating may or may not close the gap if the root causes are structural.
- **Confounding variables** — factors we haven't measured (local income levels, competitor proximity, store age, tenure of store manager) may be the real drivers of both the predictor and the outcome simultaneously.

**For leadership:** Use these regression findings as a prioritisation framework — they tell you *where to look* and *what to test*. The next step is controlled experimentation (A/B testing marketing campaigns, piloting inventory improvements in selected stores) to establish genuine causal effects.

---

## Summary

The multiple regression model (R² = 0.832) provides strong evidence that **footfall, inventory availability, customer ratings, and marketing spend** are the primary operational levers for driving monthly sales. Structural factors — store type and region — also matter significantly and should inform network strategy. Discounting has no significant sales-driving effect in this data and should be treated with caution. Leadership should prioritise footfall-driving initiatives and inventory excellence, while conducting targeted experiments to validate causal relationships before large-scale resource reallocation.
