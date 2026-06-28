# Regression Models Comparison Report (Part 3)

**Student Name:** Shreyas Bagul  
**Student ID:** 2511033  

This report provides a side-by-side comparison of the simple linear regressions and multiple linear regression models built to understand monthly sales drivers.

---

## Model Comparison Matrix

| Model Parameter / Metric | Simple Model 1 (Spend) | Simple Model 2 (Footfall) | Simple Model 3 (Discount) | Multiple Regression Model (Final) |
| :--- | :--- | :--- | :--- | :--- |
| **Model Name** | Simple Marketing Spend Model | Simple Footfall Model | Simple Discount Model | Comprehensive Performance Model |
| **Dependent Variable ($Y$)** | `monthly_sales` | `monthly_sales` | `monthly_sales` | `monthly_sales` |
| **Independent Variables ($X$)** | `marketing_spend` | `footfall` | `avg_discount_pct` | `marketing_spend`, `footfall`, `avg_discount_pct`, `inventory_availability_pct`, `competitor_distance_km`, `customer_rating`, `holiday_flag`, 3 `store_type` dummies, 3 `region` dummies |
| **Model R-squared ($R^2$)** | $16.72\%$ | $73.63\%$ | $0.83\%$ | $85.26\%$ |
| **Adjusted R-squared ($R^2_{adj}$)** | $16.46\%$ | $73.55\%$ | $0.52\%$ | $84.63\%$ |
| **F-Statistic** | $63.86$ | $887.85$ | $2.66$ | $135.25$ |
| **Significant Variables ($p < 0.05$)** | `marketing_spend` ($p < 0.001$) | `footfall` ($p < 0.001$) | None (avg_discount_pct has $p = 0.104$) | `marketing_spend` ($p < 0.001$), `footfall` ($p < 0.001$), `inventory_availability_pct` ($p < 0.001$), `competitor_distance_km` ($p < 0.001$), `customer_rating` ($p = 0.0097$), `holiday_flag` ($p = 0.0233$), `store_type_High Street` ($p = 0.0043$), `store_type_Residential` ($p < 0.001$), `region_West` ($p < 0.001$), `region_South` ($p = 0.003$) |
| **Non-Significant Variables** | N/A | N/A | `avg_discount_pct` ($p = 0.104$) | `avg_discount_pct` ($p = 0.248$), `store_type_Mall` ($p = 0.190$), `region_North` ($p = 0.115$) |

---

## Detailed Model Evaluations

### 1. Simple Model 1: Marketing Spend only
* **Description:** Regresses monthly sales against marketing spend.
* **Significant Variables:** `marketing_spend` ($p < 0.001$, coefficient = 2.130).
* **Business Usefulness:** Tells us marketing is positively associated with sales. However, because it ignores footfall, it overestimates the direct impact of marketing spend on sales (omitted variable bias). 
* **Limitations:** Explains only 16.72% of the variation in sales, leaving 83.28% unexplained. It is too simplistic to guide broad strategic choices.

### 2. Simple Model 2: Footfall only
* **Description:** Regresses monthly sales against store customer traffic.
* **Significant Variables:** `footfall` ($p < 0.001$, coefficient = 35.678).
* **Business Usefulness:** Confirms that customer traffic is the single largest predictor of sales, explaining **73.63%** of the variance. For every additional visitor, sales grow by \$35.68.
* **Limitations:** While highly predictive, footfall is an intermediate outcome. It does not tell us *how* to drive footfall or how operational factors (like stock availability, competitor proximity, and customer ratings) affect sales.

### 3. Simple Model 3: Average Discount Percentage only
* **Description:** Regresses monthly sales against average discount percentage.
* **Significant Variables:** None. `avg_discount_pct` ($p = 0.104 > 0.05$).
* **Business Usefulness:** Provides a critical warning to leadership that discounting is not correlated with monthly sales performance on its own.
* **Limitations:** Explains virtually zero variance ($R^2 = 0.83\%$).

### 4. Multiple Regression Model (Selected Model)
* **Description:** Incorporates all numerical predictors and region/store type dummy variables.
* **Significant Variables:** 6 of the 7 numerical predictors are significant ($p < 0.05$). Dummies for High Street and Residential stores, as well as West and South regions, are also significant.
* **Business Usefulness:** **Extremely high.** Explains **85.26%** of sales variance. It shows that:
  1. Marketing spend has a net return of **\$1.22** in sales (after controlling for traffic and inventory).
  2. A 1% increase in inventory availability drives **\$3,015.92** in monthly sales.
  3. Close competitor distance is associated with **higher** sales (clustering/agglomeration benefits).
  4. Higher customer ratings drive significant revenue.
  5. West and South regions are highly lucrative, whereas Residential and High Street store types lag behind Airport and Mall baselines.
* **Limitations:** The model cannot account for qualitative variables (e.g. manager capability, local economic shifts, product fashion trends). It shows correlation/association, not direct causation.

---

## Key Takeaways for Leadership

* **Avoid Omitted Variable Bias:** Relying on Simple Model 1 would lead to an over-indexing on marketing, as its coefficient (\$2.13) is inflated. Multiple regression adjusts this to a realistic \$1.22 by controlling for footfall.
* **Robust Strategic Choices:** Multiple regression is the only model that enables leadership to run "what-if" planning scenarios. For example, it can predict the sales impact of a store relocation (competitor distance change), inventory management upgrade (availability change), or service improvement program (rating change).
