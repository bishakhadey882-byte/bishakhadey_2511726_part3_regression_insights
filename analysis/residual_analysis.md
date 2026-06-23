# Residual Analysis – Part 3: Regression-Based Business Insights

## What is a Residual?

**Residual = Actual Monthly Sales − Predicted Monthly Sales**

- A **positive residual** → the store sold **more** than the model predicted (over-performing)
- A **negative residual** → the store sold **less** than the model predicted (under-performing)

The analysis below uses the **Final Model (Model 3 – Multiple Regression, R² = 0.8312)**.

---

## Step 1: Predicted Sales Calculation

Predicted sales for each record were calculated using the multiple regression equation:

```
predicted_sales = 82,185.18
                + 34.01 × footfall
                + 1.21 × marketing_spend
                + 3,048.11 × inventory_availability_pct
                + 13,520.58 × customer_rating
                + 6,089.50 × region_North
                + 20,117.94 × region_South
                + 18,492.64 × region_West
                − 24,559.91 × store_High Street
                − 13,287.02 × store_Mall
                − 42,662.45 × store_Residential
```

All 320 records have predicted and residual values. See `analysis/regression_workbook.xlsx` → Sheet "Prediction and Residuals" for the full table.

---

## Step 2: Top 5 Records with Largest POSITIVE Residuals

These stores performed **better than predicted** — they sold more than the model expected.

| Store ID | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|---|---|---|---|
| STR-1028 | 7,13,611.16 | 5,97,728.90 | **+1,15,882.26** |
| STR-1073 | 8,13,316.71 | 7,02,191.72 | **+1,11,124.99** |
| STR-1019 | 7,88,087.68 | 6,97,763.25 | **+90,324.43** |
| STR-1026 | 6,25,514.04 | 5,38,360.63 | **+87,153.41** |
| STR-1050 | 7,35,786.64 | 6,48,707.87 | **+87,078.77** |

**Business Meaning:**
These stores are outperforming what their footfall, marketing spend, inventory, and rating would suggest. They likely have exceptional staff, strong local loyalty, better product mix, or community factors not captured in the data. Leadership should study what these stores are doing right and replicate it.

---

## Step 3: Top 5 Records with Largest NEGATIVE Residuals

These stores performed **worse than predicted** — they sold less than the model expected.

| Store ID | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|---|---|---|---|
| STR-1017 | 6,85,379.08 | 8,44,584.67 | **−1,59,205.59** |
| STR-1023 | 6,27,171.90 | 7,69,876.32 | **−1,42,704.42** |
| STR-1012 | 5,95,467.60 | 7,13,036.41 | **−1,17,568.81** |
| STR-1007 | 8,00,451.94 | 9,15,003.99 | **−1,14,552.05** |
| STR-1009 | 6,41,865.03 | 7,43,049.09 | **−1,01,184.06** |

**Business Meaning:**
These stores are underperforming despite having good characteristics (footfall, marketing spend, etc.). This could indicate local operational issues, high local competition, poor store layout, staff performance problems, or product unavailability. These stores deserve a closer operational review.

---

## Step 4: Business Interpretation of Residual Patterns

| Pattern | Observation |
|---|---|
| STR-1017 (West, High Street) has the largest negative residual | West High Street stores may face competitive pressure not captured in data |
| STR-1028, STR-1019 (Mall/Residential) have large positive residuals | Some smaller stores outperform expectations — likely driven by loyal local customer base |
| Airport stores generally have smaller residuals | Airport stores are highly predictable; the model fits them well |
| No systematic bias in one direction | Model is reasonably balanced — not consistently over or under-predicting for one store type |

---

## Step 5: Is the Model Over-Predicting or Under-Predicting for Certain Store Types?

- The model tends to **over-predict for some West/High Street stores** (negative residuals)
- The model tends to **under-predict for some Residential and Mall stores** (positive residuals)
- This suggests **hidden factors** like local community strength, store manager quality, or hyperlocal events may play a role that no numeric variable can fully capture

---

## Conclusion

- The final model (R² = 0.8312) explains most of the variation but cannot explain everything.
- Residuals do not show a completely systematic bias, indicating a reasonably good model fit.
- Large residuals (> ₹1,00,000) in both directions suggest some store-level characteristics are missing from the dataset.
- Future improvement: Add store age, manager experience, or local area income data to reduce unexplained residuals.
