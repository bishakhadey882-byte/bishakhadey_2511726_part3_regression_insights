# bishakhadey_2511726_part3_regression_insights
# Part 3: Regression-Based Business Insights & Model Interpretation

**Student Name:** Bishakha Dey  
**Student ID:** bitsom_ba_2511726  
**Repository Name:** bishakhadey_2511726_part3_regression_insights   
**Tool Used:** Python (pandas, statsmodels, openpyxl), Excel

---

## 1. Business Problem Summary

The leadership team of a retail chain wants to understand what factors are driving monthly sales performance across stores. They are considering increasing marketing spend, improving inventory availability, changing discounting strategy, reallocating staff, and prioritising certain store types or regions. The goal is to use regression analysis to identify which factors are most strongly associated with monthly sales and provide a business recommendation.

---

## 2. Dataset Description

- **File name:** `business_regression_data.xlsx`
- **Location:** `data/business_regression_data.xlsx`
- **Records:** 320 rows (80 stores × 4 months)
- **Columns (14):**

| Column | Type | Description |
|---|---|---|
| store_id | Categorical | Unique store identifier |
| month | Date | Month of observation |
| region | Categorical | East, North, South, West |
| store_type | Categorical | Airport, High Street, Mall, Residential |
| marketing_spend | Numerical | Monthly marketing expenditure (₹) |
| footfall | Numerical | Monthly customer visits |
| avg_discount_pct | Numerical | Average discount percentage |
| staff_count | Numerical | Number of staff |
| inventory_availability_pct | Numerical | % of time inventory was available |
| competitor_distance_km | Numerical | Distance to nearest competitor (km) — had 6 missing values |
| holiday_flag | Binary | 1 = holiday month, 0 = non-holiday |
| customer_rating | Numerical | Customer satisfaction score (1–5) — had 8 missing values |
| monthly_sales | Numerical | **DEPENDENT VARIABLE** — monthly revenue (₹) |
| monthly_profit | Numerical | Monthly profit (₹) |

---

## 3. Dependent and Independent Variables

- **Dependent Variable (Y):** `monthly_sales`
- **Numerical Independent Variables used:** `footfall`, `marketing_spend`, `inventory_availability_pct`, `customer_rating`
- **Categorical Variables converted to dummies:** `region`, `store_type`
- **Variables not used in final model:** `avg_discount_pct` (weak signal), `competitor_distance_km` (missing values, inconsistent signal), `staff_count`, `holiday_flag`, `monthly_profit` (outcome variable, not predictor)

---

## 4. Regression Approach

Three models were built:

| Model | Type | Variables | R-squared |
|---|---|---|---|
| Model 1 | Simple Regression | footfall | 0.7363 |
| Model 2 | Simple Regression | marketing_spend | 0.1672 |
| Model 3 | Multiple Regression ★ FINAL | footfall + marketing_spend + inventory_availability_pct + customer_rating + region dummies + store_type dummies | **0.8312** |

---

## 5. Dummy Variable Approach

Two categorical variables were converted to dummy variables:

**Region** (Reference Category: **East**):
- `region_North`, `region_South`, `region_West` were created
- East was dropped to avoid the dummy variable trap (perfect multicollinearity)

**Store Type** (Reference Category: **Airport**):
- `store_High Street`, `store_Mall`, `store_Residential` were created
- Airport was dropped as the reference category

---

## 6. Model Comparison Summary

| Model | R-squared | Significant Variables | Best For |
|---|---|---|---|
| Simple – footfall | 0.7363 | footfall | Quick estimate |
| Simple – marketing | 0.1672 | marketing_spend | Understanding ROI only |
| **Multiple – Final** | **0.8312** | footfall, marketing_spend, inventory_availability_pct, customer_rating, region_South, region_West, store_High Street, store_Residential | **Full business decisions** |

---

## 7. Final Model Selected

**Model 3 – Multiple Regression (R² = 0.8312)**

The multiple regression model explains 83.1% of the variation in monthly sales and includes the most complete set of business-relevant predictors.

**Key findings:**
- **Footfall** is the strongest predictor: +₹34 per additional visitor
- **Inventory availability** matters significantly: +₹3,048 per 1% improvement
- **Customer rating** drives sales: +₹13,521 per 1-point improvement
- **South and West regions** outperform East by ₹20,118 and ₹18,493 respectively
- **Residential stores** significantly underperform Airport stores by ₹42,662

---

## 8. Business Recommendation

1. **Drive footfall** — invest in local marketing, events, and community programs especially for Residential stores
2. **Improve inventory availability** — set a chain-wide minimum of 90% availability
3. **Raise customer satisfaction scores** — train staff, resolve complaints faster, improve store experience
4. **Prioritise South and West** for new investments — these regions outperform East significantly

---

## 9. Assumptions and Limitations

- **Assumptions:** Linear relationship between variables and sales; residuals are approximately normally distributed; no perfect multicollinearity (verified by dropping reference categories)
- **Limitations:**
  - Regression shows association, not causation
  - Only 4 months of data — seasonal effects not fully captured
  - Missing variables: staff quality, local competition, store age not in dataset
  - Some stores show large residuals, suggesting store-specific unobserved effects

---

## 10. Screenshots Included

| Screenshot File | Shows |
|---|---|
| `screenshots/simple_regression_output.png` | Simple regression (footfall model) output |
| `screenshots/multiple_regression_output.png` | Multiple regression output with all variables |
| `screenshots/residuals_preview.png` | Predicted values and residuals table |
| `screenshots/model_comparison_preview.png` | Model comparison table |

---

## Repository Structure

```
bishakhadey_2511726_part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md

Note: Github automatically sorts the files alphabetically.
```
