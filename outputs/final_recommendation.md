# Final Business Recommendation – Part 3: Regression-Based Business Insights

## Business Context

As a business analyst for a retail chain, the task was to identify which factors drive monthly sales performance across stores and provide a data-backed recommendation to the leadership team.

- **Dataset:** 320 records across 80 stores, 4 months, 4 regions (East, North, South, West), 4 store types (Airport, High Street, Mall, Residential)
- **Analysis Method:** Simple Linear Regression (2 models) + Multiple Linear Regression with dummy variables
- **Final Model:** Multiple Regression (R² = 0.8312, Adj R² = 0.8257)

---

## 1. Which Factors Appear Most Strongly Associated with Monthly Sales?

Based on the final multiple regression model, the following variables are the **strongest drivers** of monthly sales (all statistically significant at p < 0.05):

| Rank | Factor | Impact per Unit | Significance |
|---|---|---|---|
| 1 | **Footfall** (customer visits/month) | +₹34.01 per visitor | p < 0.0001 |
| 2 | **Inventory Availability (%)** | +₹3,048 per 1% improvement | p < 0.0001 |
| 3 | **Customer Rating** (1–5 scale) | +₹13,521 per 1-point improvement | p = 0.005 |
| 4 | **Marketing Spend (₹)** | +₹1.21 per ₹1 spent | p < 0.0001 |
| 5 | **South Region** (vs East) | +₹20,118 premium | p = 0.005 |
| 6 | **West Region** (vs East) | +₹18,493 premium | p = 0.003 |
| 7 | **Residential Store Type** (vs Airport) | −₹42,662 penalty | p < 0.0001 |
| 8 | **High Street Store Type** (vs Airport) | −₹24,560 penalty | p = 0.008 |

---

## 2. Which Variables Should Leadership Focus On?

### Priority 1 — Drive Footfall (Most Impactful)
Footfall is the **#1 driver** of monthly sales. It alone explained 73.6% of variation in a simple regression.
- Every 1,000 additional monthly visitors = approximately **₹34,000 more in revenue**
- **Actions:** In-store events, loyalty programs, better store signage, local partnerships, social media campaigns targeting nearby areas

### Priority 2 — Improve Inventory Availability
Each 1% improvement in stock availability drives **₹3,048 more per month**.
- Current average inventory availability across stores is ~87.5%
- Getting all stores to 90%+ could generate significant incremental revenue at scale
- **Actions:** Better demand forecasting, faster restocking, supplier lead time reduction, store-level safety stock planning

### Priority 3 — Improve Customer Satisfaction Ratings
A 1-point increase in customer rating correlates with **₹13,521 more in monthly sales**.
- This likely reflects repeat visits, word-of-mouth, and trust effects
- **Actions:** Staff training programs, complaint resolution processes, store cleanliness audits, faster checkout

### Priority 4 — Review Marketing ROI
Marketing spend is statistically significant (p < 0.0001), but the return is modest: **₹1.21 in sales per ₹1 spent**.
- Marketing works better when combined with high inventory and good customer experience
- **Actions:** Align marketing campaigns with peak footfall periods; ensure inventory is ready before running promotions

---

## 3. Which Variables Should NOT Be Over-Interpreted?

| Variable | Why Not to Over-interpret |
|---|---|
| **region_North** | P-value = 0.387 — not statistically significant. North vs East difference could be random. |
| **store_Mall** | P-value = 0.170 — not statistically significant. After controlling for footfall and other factors, malls do not significantly outperform Airport stores. |
| **avg_discount_pct** | Weak marginal contribution once footfall was included. Higher discounts do not automatically lead to higher monthly sales in this dataset. |
| **competitor_distance_km** | Had missing values and inconsistent signal. Should not drive major strategic decisions without cleaner data. |

---

## 4. What Business Action Would I Recommend?

**Top 3 Recommended Actions for Leadership:**

### Action 1: Launch a Footfall Acceleration Program for Residential Stores
Residential stores earn ₹42,662 less than Airport stores after controlling for all factors. Most of them also have lower footfall. A targeted footfall-boosting program (community events, hyperlocal promotions) could unlock the most revenue in the shortest time.

### Action 2: Set a Chain-Wide Inventory Availability Target of 90%
The data clearly shows that every percentage point of better availability drives nearly ₹3,048 in incremental monthly sales. This is a reliable, controllable lever. Invest in supply chain improvements to enforce a 90% minimum across all stores.

### Action 3: Prioritize South and West Regions for New Investments
Both South (p=0.005, +₹20,118) and West (p=0.003, +₹18,493) stores significantly outperform East region stores after controlling for all other factors. New store openings and investment decisions should weight these regions more heavily.

---

## 5. What Risks and Limitations Should Leadership Keep in Mind?

| Risk/Limitation | Explanation |
|---|---|
| **Correlation ≠ Causation** | The model shows association, not proof that changing one variable causes sales to change. A/B experiments are needed to confirm causation. |
| **Short observation window** | Data covers only 4 months. Seasonal effects (festive seasons, summer slowdown) are not fully captured. |
| **Missing variables** | Staff quality, store age, local competition intensity, product assortment width are not in the dataset but likely influence sales. |
| **Reverse causation risk** | Higher sales stores may receive larger marketing budgets — making marketing look more correlated with sales than it actually causes. |
| **No store-level fixed effects** | Some stores consistently over- or under-perform (e.g., STR-1017 always under-predicts). This permanent store quality effect is not modelled. |

---

## 6. Why Does Regression Show Association but Not Automatically Prove Causation?

Regression measures **how strongly two variables move together** in the historical data. But a correlation between footfall and sales does not automatically mean that **increasing footfall** will **cause** sales to rise.

**Possible alternative explanations:**
- Stores with naturally high sales are placed in busy areas (selection effect — location causes both high footfall and high sales, not one causing the other)
- Customers visit because the store already has good products and reputation (reverse causation — sales quality drives footfall, not footfall driving sales)

**To prove causation**, leadership would need a **randomised controlled experiment** (RCT): randomly assign some stores a footfall-boosting intervention and compare their sales against a control group. Only then can causation be claimed confidently.

Our regression provides the **best hypothesis** for where to focus resources, but all conclusions should be validated with business judgement and real-world pilots before full-scale investment.

---

## Summary

| Question | Answer |
|---|---|
| Strongest factor | Footfall |
| Best operational lever | Inventory availability |
| Best service improvement | Customer rating |
| Best region for investment | South and West |
| Store type with most potential improvement | Residential (underperforms Airport by ₹42,662) |
| Best model | Multiple Regression (R² = 0.8312) |
| Can we prove causation? | No — regression shows association only |
