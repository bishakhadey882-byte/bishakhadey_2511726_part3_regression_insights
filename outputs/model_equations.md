# Model Equations – Part 3: Regression-Based Business Insights

---

## 1. Simple Regression Equations

### Model 1: monthly_sales ~ footfall

```
monthly_sales = 446,410.58 + 35.68 × footfall
```

**Coefficient Explanation:**
- **Intercept (446,410.58):** Hypothetical base sales if a store had zero footfall. Not meaningful in practice but mathematically required.
- **footfall (35.68):** For every 1 additional customer who visits the store in a month, monthly sales increase by approximately ₹35.68. Since typical footfall ranges from 1,000 to 13,000 customers, this is a very powerful lever.
- **R-squared = 0.7363:** footfall alone explains 73.6% of all variation in monthly sales — a very strong single predictor.
- **P-value < 0.0001:** Highly statistically significant.

---

### Model 2: monthly_sales ~ marketing_spend

```
monthly_sales = 560,777.35 + 2.13 × marketing_spend
```

**Coefficient Explanation:**
- **Intercept (560,777.35):** Base monthly sales if zero marketing spend is applied.
- **marketing_spend (2.13):** Every ₹1 spent on marketing is associated with ₹2.13 more in monthly sales — a positive but relatively small marginal return.
- **R-squared = 0.1672:** marketing_spend alone explains only 16.7% of sales variation — weak as a standalone predictor.
- **P-value < 0.0001:** Statistically significant, but not practically sufficient on its own.

---

## 2. Multiple Regression Equation (Final Model)

```
monthly_sales = 82,185.18
              + 34.01 × footfall
              + 1.21  × marketing_spend
              + 3,048.11 × inventory_availability_pct
              + 13,520.58 × customer_rating
              + 6,089.50  × region_North        (NOT significant)
              + 20,117.94 × region_South
              + 18,492.64 × region_West
              − 24,559.91 × store_High Street
              − 13,287.02 × store_Mall          (NOT significant)
              − 42,662.45 × store_Residential
```

---

## 3. Explanation of Each Coefficient

| Variable | Coefficient | P-value | Significant? | Business Meaning |
|---|---|---|---|---|
| Intercept | 82,185.18 | 0.082 | NO | Base when all numeric vars = 0, Airport store in East region. Not practically meaningful. |
| footfall | 34.01 | < 0.0001 | YES | Each extra visitor per month → ₹34 more in sales |
| marketing_spend | 1.21 | < 0.0001 | YES | Each ₹1 in marketing → ₹1.21 more in sales |
| inventory_availability_pct | 3,048.11 | < 0.0001 | YES | Each 1% better stock availability → ₹3,048 more in sales |
| customer_rating | 13,520.58 | 0.005 | YES | 1-point rating improvement → ₹13,521 more in sales |
| region_North | 6,089.50 | 0.387 | NO | North stores earn ₹6,090 more than East — but this is NOT statistically significant |
| region_South | 20,117.94 | 0.005 | YES | South stores earn ₹20,118 more than East region stores |
| region_West | 18,492.64 | 0.003 | YES | West stores earn ₹18,493 more than East region stores |
| store_High Street | -24,559.91 | 0.008 | YES | High Street stores earn ₹24,560 LESS than Airport stores |
| store_Mall | -13,287.02 | 0.170 | NO | Mall stores earn ₹13,287 less than Airport — but NOT statistically significant |
| store_Residential | -42,662.45 | < 0.0001 | YES | Residential stores earn ₹42,662 LESS than Airport stores |

---

## 4. Explanation of Dummy Variables

### What are Dummy Variables?

Dummy variables convert a categorical text column (like "region" with values East/North/South/West) into separate 0/1 binary columns so that regression — which only works with numbers — can use them.

Each row gets a **1** if it belongs to that category, and **0** if it does not.

---

### Region Dummy Variables

- **Original column:** `region` (values: East, North, South, West)
- **Reference category (dropped):** **East**
- **Dummies created:** `region_North`, `region_South`, `region_West`

| region value | region_North | region_South | region_West |
|---|---|---|---|
| East | 0 | 0 | 0 |
| North | 1 | 0 | 0 |
| South | 0 | 1 | 0 |
| West | 0 | 0 | 1 |

**Interpretation:** Each region dummy coefficient tells us how much more (or less) a store in that region earns compared to an East region store, keeping everything else the same.

---

### Store Type Dummy Variables

- **Original column:** `store_type` (values: Airport, High Street, Mall, Residential)
- **Reference category (dropped):** **Airport**
- **Dummies created:** `store_High Street`, `store_Mall`, `store_Residential`

| store_type value | store_High Street | store_Mall | store_Residential |
|---|---|---|---|
| Airport | 0 | 0 | 0 |
| High Street | 1 | 0 | 0 |
| Mall | 0 | 1 | 0 |
| Residential | 0 | 0 | 1 |

**Interpretation:** Each store type dummy tells us how much more (or less) that store type earns compared to Airport stores, keeping everything else the same.

---

## 5. Why Drop One Category? (Avoiding the Dummy Variable Trap)

If we include all 4 regions as dummies, one can always be perfectly predicted from the others:
- East = 1 only when North = 0, South = 0, West = 0

This creates **perfect multicollinearity**, which breaks regression math (the matrix becomes non-invertible). So we always drop one category and use it as the **reference/baseline** for comparison.

---

## 6. Final Model Selected

**Selected Model: Model 3 – Multiple Regression**

**R-squared = 0.8312 | Adjusted R-squared = 0.8257**

**Reason for Selection:**
1. Highest R-squared among all models tested (83.1% of variation explained)
2. All four numerical predictors are statistically significant (p < 0.05)
3. Dummy variables for region and store type add meaningful contextual information
4. Provides actionable business insights on which levers drive sales the most
5. Adjusted R-squared (0.8257) is close to R-squared, confirming no over-fitting

**Why not Model 1 or 2?**
- Model 1 (footfall only) is strong but ignores marketing, inventory, ratings, and location effects
- Model 2 (marketing only) explains only 16.7% of variation — far too weak for business decisions
