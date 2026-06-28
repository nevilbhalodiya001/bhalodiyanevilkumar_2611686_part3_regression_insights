# Residual Analysis

## Final Model Used

**Multiple Regression Model** (Model 3)  
Residual = Actual Monthly Sales − Predicted Monthly Sales

A positive residual means the store performed **better** than the model predicted.  
A negative residual means the store performed **worse** than the model predicted.

---

## Top 5 Records with Largest Positive Residuals (Under-Predicted by Model)

| Store ID | Month | Region | Store Type | Actual Sales ($) | Predicted Sales ($) | Residual ($) |
|----------|-------|--------|------------|-----------------|-------------------|-------------|
| STR-1028 | Apr 2025 | East | Mall | 713,611 | 600,895 | **+112,716** |
| STR-1073 | Mar 2025 | East | Residential | 813,317 | 707,118 | **+106,199** |
| STR-1019 | Mar 2025 | East | Residential | 788,088 | 695,449 | **+92,639** |
| STR-1069 | Apr 2025 | West | High Street | 686,738 | 595,082 | **+91,656** |
| STR-1050 | Apr 2025 | North | Residential | 735,787 | 646,236 | **+89,551** |

### Business Interpretation (Positive Residuals)

These stores are **outperforming** model expectations. The model under-predicts their sales, suggesting they have advantages not fully captured by the variables in our model. Possible explanations include:

- **Unique store-level advantages:** Exceptional store managers, superior product mix, local community events, or loyalty programmes not captured in the dataset.
- **Unmodelled location factors:** Proximity to high-footfall areas, transit hubs, or anchor tenants in a mall that drive extra traffic.
- **April surge stores (STR-1028, STR-1069, STR-1050):** These stores may have run local promotions or benefited from end-of-quarter effects not in the data.
- **East region stores (STR-1028, STR-1073, STR-1019):** May have had one-off events (local festivals, new nearby developments) that boosted sales beyond model predictions.

**Recommendation:** Investigate what these stores are doing differently and identify transferable best practices.

---

## Top 5 Records with Largest Negative Residuals (Over-Predicted by Model)

| Store ID | Month | Region | Store Type | Actual Sales ($) | Predicted Sales ($) | Residual ($) |
|----------|-------|--------|------------|-----------------|-------------------|-------------|
| STR-1017 | Mar 2025 | West | High Street | 685,379 | 844,932 | **−159,553** |
| STR-1023 | Feb 2025 | South | Mall | 627,172 | 773,046 | **−145,874** |
| STR-1012 | Jan 2025 | West | Residential | 595,468 | 715,333 | **−119,865** |
| STR-1007 | Feb 2025 | West | Mall | 800,452 | 913,128 | **−112,676** |
| STR-1014 | Jan 2025 | West | High Street | 463,534 | 563,485 | **−99,950** |

### Business Interpretation (Negative Residuals)

These stores are **underperforming** relative to model predictions. The model expects much higher sales given their footfall, marketing spend, inventory, and location — but actual sales fall significantly short. Possible explanations include:

- **West region concentration (4 of 5 stores):** The West region coefficient is positive in the model, but these specific West stores are not delivering. This could indicate submarket variation within the West region that the region-level dummy cannot capture.
- **Operational issues:** Poor customer experience, stock problems on specific product lines, staff turnover, or store condition issues not captured in the data.
- **STR-1014 (Jan 2025):** The largest underperformer in absolute terms during a typically slow month. Could be a store with structural challenges (poor location within West, high competition nearby).
- **STR-1023 (South, Feb 2025):** South has a positive regional coefficient overall, but this store significantly underperforms — potential local competitive pressure or operational issue.

---

## Model Under-prediction vs Over-prediction Patterns

### Potential Systematic Patterns

- **West region stores are disproportionately represented in negative residuals** (4 out of top 5). This suggests that while West stores on average outperform East, there is significant within-region variation. The West dummy may be masking both high-performing and struggling stores.
- **East region stores dominate positive residuals**, suggesting some East stores consistently punch above their weight relative to their predictor values.
- **The model may over-predict for stores in highly competitive West submarkets** and under-predict for stores benefiting from unreported local advantages (events, unique catchment areas).

### Residual Distribution Summary

- Mean residual: ~0 (as expected for OLS)
- Largest positive residual: +$112,716 (STR-1028, Apr 2025)
- Largest negative residual: −$159,553 (STR-1017, Mar 2025)
- The spread of residuals suggests the model is generally well-calibrated but cannot fully account for store-specific idiosyncrasies.

---

## Conclusion

The model performs well overall (R² = 0.832) but certain stores are systematically over- or under-predicted. Leadership should:

1. **Audit the 5 worst-performing stores** (largest negative residuals) to identify operational or local issues.
2. **Study the 5 best over-performing stores** (largest positive residuals) to identify and replicate success factors.
3. **Investigate within-West variation** — the West region as a whole is positive, but some West stores consistently underperform.
