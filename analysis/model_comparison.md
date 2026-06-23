# Model Comparison – Part 3: Regression-Based Business Insights

## Overview
Three regression models were built and compared to identify the best predictor of `monthly_sales`.

---

## Comparison Table

| Required Item | Model 1 – Simple (footfall) | Model 2 – Simple (marketing_spend) | Model 3 – Multiple Regression |
|---|---|---|---|
| **Model Name** | Simple Regression – footfall | Simple Regression – marketing_spend | Multiple Regression (Final Model) |
| **Dependent Variable** | monthly_sales | monthly_sales | monthly_sales |
| **Independent Variables** | footfall | marketing_spend | footfall, marketing_spend, inventory_availability_pct, customer_rating, region dummies, store_type dummies |
| **R-squared** | 0.7363 | 0.1672 | **0.8312** |
| **Adj R-squared** | N/A | N/A | **0.8257** |
| **Significant Variables** | footfall (p < 0.0001) | marketing_spend (p < 0.0001) | footfall, marketing_spend, inventory_availability_pct, customer_rating, region_South, region_West, store_High Street, store_Residential |
| **Business Usefulness** | Good – footfall alone explains 73.6% of variation | Weak – only explains 16.7% of variation | **Best – explains 83.1% of variation; supports decisions** |
| **Limitations** | Ignores marketing, inventory, region, store type | Very weak standalone predictor | Cannot prove causation; region_North and store_Mall not significant |

---

## Model 1 – Simple Regression: footfall

**Equation:** `monthly_sales = 446,410.58 + 35.68 × footfall`

- **R-squared:** 0.7363
- **P-value (footfall):** < 0.0001 — highly significant
- **Interpretation:** Every 1 additional customer visiting the store is associated with approximately ₹35.68 more in monthly sales.
- **Business Use:** Strong standalone predictor. Useful for quick store-level forecasts when only footfall data is available.

---

## Model 2 – Simple Regression: marketing_spend

**Equation:** `monthly_sales = 560,777.35 + 2.13 × marketing_spend`

- **R-squared:** 0.1672
- **P-value (marketing_spend):** < 0.0001 — statistically significant but weak
- **Interpretation:** Every ₹1 increase in marketing spend is associated with ₹2.13 more in monthly sales.
- **Business Use:** Weak standalone model. Marketing matters, but must be combined with other variables for meaningful predictions.

---

## Model 3 – Multiple Regression (Final Model)

**R-squared:** 0.8312 | **Adj R-squared:** 0.8257

**Variables and their impact:**

| Variable | Coefficient | P-value | Significant? |
|---|---|---|---|
| Intercept | 82,185.18 | 0.082 | NO |
| footfall | 34.01 | < 0.0001 | YES |
| marketing_spend | 1.21 | < 0.0001 | YES |
| inventory_availability_pct | 3,048.11 | < 0.0001 | YES |
| customer_rating | 13,520.58 | 0.005 | YES |
| region_North | 6,089.50 | 0.387 | NO |
| region_South | 20,117.94 | 0.005 | YES |
| region_West | 18,492.64 | 0.003 | YES |
| store_High Street | -24,559.91 | 0.008 | YES |
| store_Mall | -13,287.02 | 0.170 | NO |
| store_Residential | -42,662.45 | < 0.0001 | YES |

- **Business Use:** Best model. Explains 83.1% of monthly sales variation and gives actionable direction on footfall, inventory, ratings, and location.

---

## Final Model Selected

**Model 3 (Multiple Regression)** is selected as the final model.

**Reason:** Highest R-squared (0.8312), includes both numerical and dummy-encoded categorical variables, and provides the most complete and actionable picture of what drives monthly sales.

---

## Limitations

- Regression shows **association**, not causation.
- The model does not capture seasonality, competitor pricing, or external economic events.
- region_North and store_Mall were **not statistically significant** — these effects may be absorbed by other variables already in the model.
- Data covers only 4 months — longer time series would improve reliability.
