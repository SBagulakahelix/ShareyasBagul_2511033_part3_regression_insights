# Residual Analysis Report (Part 3)

**Student Name:** Shreyas Bagul  
**Student ID:** 2511033  

This report examines the residuals (actual sales minus predicted sales) from our selected Multiple Linear Regression Model to identify stores outperforming or underperforming expectations, discuss subgroup predictability, and outline business implications.

---

## 1. Top 5 Positive Residuals (Under-Predicted by the Model)

Positive residuals represent stores where **Actual Sales exceeded Predicted Sales**. These stores are significantly outperforming the model's expectations based on their marketing spend, footfall, ratings, region, and type.

| Store ID | Month | Region | Store Type | Actual Sales | Predicted Sales | Positive Residual (Outperformance) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **STR-1058** | 2025-02-01 | East | Mall | \$870,937.40 | \$750,774.17 | **+\$120,163.23** |
| **STR-1028** | 2025-04-01 | East | High Street | \$713,611.16 | \$610,623.71 | **+\$102,987.45** |
| **STR-1073** | 2025-03-01 | East | High Street | \$813,316.71 | \$716,285.47 | **+\$97,031.24** |
| **STR-1050** | 2025-04-01 | North | Mall | \$735,786.64 | \$652,186.62 | **+\$83,600.02** |
| **STR-1069** | 2025-04-01 | West | Residential | \$686,737.87 | \$604,342.73 | **+\$82,395.14** |

### Business Interpretation:
These stores possess local competitive advantages not captured by the regression model. Possible explanations include:
* **High Conversion Rates:** Visitors (footfall) are highly motivated to buy, potentially due to exceptional sales staff or local demand.
* **Micro-Market Wealth:** The neighborhood has higher average transaction sizes or purchasing power, driving higher sales from standard footfall.
* **Weak Competitors:** Although competitors are nearby, they may have poor stock, service, or reputation, diverting extra sales to our stores.
* **Synergy with Co-located Stores:** Stores like STR-1058 (Mall) might benefit from being next to highly popular anchor tenants (e.g. supermarkets, major brands) that draw high-intent buyers.

---

## 2. Top 5 Negative Residuals (Over-Predicted by the Model)

Negative residuals represent stores where **Actual Sales fell short of Predicted Sales**. These stores are underperforming relative to what their inputs (marketing spend, visitor traffic, etc.) should produce.

| Store ID | Month | Region | Store Type | Actual Sales | Predicted Sales | Negative Residual (Underperformance) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **STR-1023** | 2025-02-01 | South | Mall | \$627,171.90 | \$771,777.82 | **-\$144,605.92** |
| **STR-1017** | 2025-03-01 | West | High Street | \$685,379.08 | \$812,833.63 | **-\$127,454.55** |
| **STR-1007** | 2025-02-01 | West | Mall | \$800,451.94 | \$909,572.13 | **-\$109,120.19** |
| **STR-1012** | 2025-01-01 | West | Residential | \$595,467.60 | \$701,958.97 | **-\$106,491.37** |
| **STR-1068** | 2025-01-01 | East | Residential | \$660,633.99 | \$749,737.57 | **-\$89,103.58** |

### Business Interpretation:
These stores have operational bottlenecks or severe local head-winds. Possible explanations include:
* **Friction and Service Issues:** High traffic (footfall) is not converting to transactions due to long checkout lines, poor layout, or unhelpful staff.
* **Pricing Mismatch:** Local competitors may be running aggressive pricing strategies that drain our customer share, which competitor distance alone does not capture.
* **Product Mix Mismatch:** The store has high inventory availability, but of items that do not match local shopper tastes (high stock of dead inventory).
* **Access Restraints:** Roadworks or poor parking options may frustrate shoppers, leading to lower spending even if visitors enter the store.

---

## 3. Subgroup Predictability Analysis (Bias and Mean Absolute Error)

We analyzed the residuals across different categories to check for systematic prediction bias (whether the model consistently over-predicts or under-predicts certain subgroups).

### Model Bias Analysis (Mean Residual)
* **By Store Type:** Airport ($0.00$), High Street ($0.00$), Mall ($0.00$), Residential ($0.00$).
* **By Region:** East ($0.00$), West ($0.00$), North ($0.00$), South ($0.00$).
* **Business Meaning:** Because our multiple regression model contains dummy variables for all categories (minus reference groups) alongside an intercept, the average residual for each category is mathematically equal to zero. This means **the model has zero systematic bias**—it does not consistently over-predict or under-predict any region or store type.

### Group Predictability Analysis (Mean Absolute Error - MAE)
While the average residuals are zero, the **Mean Absolute Error (MAE)** shows how far off our predictions are in absolute terms:

1. **By Store Type:**
   * **Airport:** \$33,630.87 (Highest variance, hardest to predict)
   * **Mall:** \$33,062.37
   * **Residential:** \$30,909.87
   * **High Street:** \$29,829.44 (Lowest variance, easiest to predict)
2. **By Region:**
   * **East:** \$33,727.38 (Hardest to predict, highest variance)
   * **West:** \$30,606.22
   * **South:** \$29,930.02
   * **North:** \$29,474.77 (Most predictable region)

### Strategic Recommendations:
* **Investigate STR-1023 and STR-1017:** These stores are falling short of expectations by over \$120k. A regional manager should audit these stores immediately to check conversion rates, inventory mix, and staff service quality.
* **Study STR-1058 and STR-1028:** These stores are beating expectations by over \$100k. Document their local practices (e.g. employee scheduling, visual merchandising) and share them as best practices across the chain.
