# Regression-Based Business Insights & Model Interpretation (Part 3)

**Student Name:** Shreyas Bagul  
**Student ID:** 2511033  

---

## 1. Business Problem Summary

This project addresses a retail sales optimization scenario. The leadership team of a retail chain wants to understand what factors are driving monthly sales performance across stores to make informed decisions about:
* Marketing spend allocation
* Inventory availability management
* Product pricing and discounting strategy
* Staffing and store manager training
* Store formats and real estate expansion locations

Using linear regression analysis on historical store performance records, our goal is to identify which factors are most strongly associated with monthly sales, evaluate the returns of marketing investments, and guide strategic resource allocation.

---

## 2. Dataset Description

The dataset (`data/business_regression_data.xlsx`, sheet `store_performance`) contains **320 observations** (representing 80 stores tracked over 4 months: January to April 2025).

### Variable Schema:
* **`store_id` (Categorical/Unique ID):** Unique identifier for each store (not used in regression, but used for tracking and residual analysis).
* **`month` (Date/Time):** Monthly reporting period.
* **`region` (Categorical):** Business region (`East`, `West`, `North`, `South`).
* **`store_type` (Categorical):** Store format (`Airport`, `High Street`, `Mall`, `Residential`).
* **`marketing_spend` (Continuous):** Monthly marketing budget allocated to the store in USD.
* **`footfall` (Discrete Integer):** Monthly visitor traffic count.
* **`avg_discount_pct` (Continuous Ratio):** Average monthly discount rate applied (stored as a fraction, e.g. 0.12 for 12%).
* **`staff_count` (Discrete Integer):** Count of store employees.
* **`inventory_availability_pct` (Continuous Float):** Average stock availability rate (scale of 0-100, e.g., 88.3 for 88.3%).
* **`competitor_distance_km` (Continuous Float):** Distance in kilometers to the nearest competitor (contained 6 missing values).
* **`holiday_flag` (Binary/Boolean):** 1 if the month contained a major holiday period; 0 otherwise.
* **`customer_rating` (Continuous Float):** Average monthly customer feedback score (scale of 1-5, contained 8 missing values).
* **`monthly_sales` (Continuous - Dependent Variable):** Monthly store revenue in USD.
* **`monthly_profit` (Continuous - Secondary Metric):** Monthly store net profit in USD.

---

## 3. Regression & Dummy Variable Approach

### Data Imputation:
* Missing values in `competitor_distance_km` and `customer_rating` were imputed using each **store's own average value** from the other months. This localizes the imputation and avoids distortion from global dataset averages.

### Dummy Variable Mapping:
* To include categorical `store_type` and `region` in the multiple regression, we mapped them to binary dummy columns (0 or 1) using Excel `IF` formulas.
* To prevent perfect multicollinearity (the **dummy variable trap**), we omitted one category from each set:
  * **`store_type` Reference Group:** `Airport`
  * **`region` Reference Group:** `East`

---

## 4. Models Summary & Selection

We ran three simple linear regressions and one comprehensive multiple regression model:

1. **Simple Model 1 (Marketing Spend):** Monthly sales regressed on marketing spend. $R^2 = 16.72\%$. Spend coefficient is positive and significant (\$2.13).
2. **Simple Model 2 (Footfall):** Monthly sales regressed on customer traffic. $R^2 = 73.63\%$. Footfall is highly significant (\$35.68).
3. **Simple Model 3 (Discount %):** Monthly sales regressed on average discount rate. $R^2 = 0.83\%$. Coefficient is negative and **not statistically significant** ($p = 0.104$).
4. **Multiple Regression Model (Final Model):** Regresses monthly sales against all numerical predictors and category dummies. $R^2 = 85.26\%$ (Adjusted $R^2 = 84.63\%$).

### Final Model Selection:
The **Multiple Linear Regression Model** was selected because it explains **85.26%** of sales variance and controls for collinearity/omitted variable bias (specifically showing that the true net return of marketing spend is \$1.22 per dollar spent, down from the biased simple regression estimate of \$2.13).

---

## 5. Key Strategic Recommendations

1. **Prioritize Inventory over Discounting:** Inventory availability is a major sales driver—a 1% increase in availability increases store sales by **\$3,015.92**. Average discount is **not significant** ($p = 0.248$). Leadership should stop price-slashing promotions and invest in supply chain efficiency to keep shelves stocked.
2. **Cluster Stores Near Competitors:** Competitor distance has a negative coefficient of **-\$3,338.62 per km** ($p < 0.001$). Retail stores perform better when clustered near other competitors (agglomeration effect). Focus expansion on high-traffic shopping districts and malls, rather than isolated residential zones.
3. **Expand in West and South Regions:** West region stores sell **\$25,292.55** more per month, and South region stores sell **\$20,067.81** more than East region stores baselines.
4. **Maintain Profitable Marketing:** Marketing has a net return of **\$1.22 in sales** per \$1 spent ($p < 0.001$), proving its viability.

---

## 6. Assumptions and Limitations

* **Association vs. Causation:** Regression demonstrates statistical association, not causation. For example, closer competitors are associated with higher sales due to location quality, but opening a competitor next door will not automatically increase our sales.
* **Scale of Variables:** Average discount percentage is a decimal fraction (0.12), whereas inventory availability is a percentage scale (71-99). The coefficients reflect these scales.
* **Unspecification Risk:** 14.74% of the variance in monthly sales remains unexplained by the model (e.g. store manager competence, roadworks, visual merchandising).

---

## 7. Included Screenshots (`screenshots/`)

| Screenshot File | Description |
| :--- | :--- |
| `simple_regression_output.png` | OLS coefficient and summary output table for the Simple Footfall Model. |
| `multiple_regression_output.png` | OLS coefficient and summary diagnostics table for the Multiple Regression Model. |
| `residuals_preview.png` | Calculation preview table showing actual sales, predicted sales, and residual errors. |
| `model_comparison_preview.png` | Side-by-side comparison table of fit diagnostics and coefficients for all models. |
