# Model Equations & Statistical Interpretation (Part 3)

**Student Name:** Shreyas Bagul  
**Student ID:** 2511033  

This document presents the mathematical equations of our simple and multiple linear regression models, interprets each coefficient, and justifies the final model selection for store monthly sales performance analysis.

---

## 1. Simple Linear Regression Equations

Simple linear regression models evaluate the impact of a single predictor on monthly sales.

### Model 1: Marketing Spend
* **Equation:**
  $$\widehat{\text{monthly\_sales}} = 560,777.345 + 2.130 \times \text{marketing\_spend}$$
* **Explanatory Power ($R^2$):** $16.72\%$
* **Interpretation:**
  * **Intercept (\$560,777.35):** If marketing spend is zero, a store is predicted to generate base monthly sales of \$560,777.35.
  * **Coefficient (2.130):** For every \$1 increase in monthly marketing spend, sales increase by \$2.13. This effect is positive and highly statistically significant ($p < 0.001$), suggesting marketing is a useful and profitable sales driver on its own.

### Model 2: Footfall (Customer Visitors)
* **Equation:**
  $$\widehat{\text{monthly\_sales}} = 446,410.583 + 35.678 \times \text{footfall}$$
* **Explanatory Power ($R^2$):** $73.63\%$
* **Interpretation:**
  * **Intercept (\$446,410.58):** If store footfall is zero (no visitors), predicted base monthly sales are \$446,410.58.
  * **Coefficient (35.678):** For every additional customer visitor (footfall unit), monthly sales increase by \$35.68. This is extremely statistically significant ($p < 0.001$) and explains the vast majority of store sales variance (73.63%).

### Model 3: Average Discount Percentage
* **Equation:**
  $$\widehat{\text{monthly\_sales}} = 697,835.630 - 138,730.455 \times \text{avg\_discount\_pct}$$
* **Explanatory Power ($R^2$):** $0.83\%$ (essentially zero)
* **Interpretation:**
  * **Intercept (\$697,835.63):** Predicted monthly sales with a 0% average discount rate are \$697,835.63.
  * **Coefficient (-138,730.45):** This suggests that a 1 percentage point increase in average discount (e.g. from 10% to 11%, represented as 0.10 to 0.11) is associated with a decrease of \$1,387.30 in monthly sales. 
  * **Significance:** This predictor is **not statistically significant** ($p = 0.104 > 0.05$). Average discount percentage on its own does not have a reliable, statistically significant relationship with monthly sales.

---

## 2. Multiple Linear Regression Equation

The multiple regression model includes all numerical variables and store/regional dummy variables.

### The Equation:
$$\begin{aligned}
\widehat{\text{monthly\_sales}} = & 109,801.772 \\
& + 1.217 \times \text{marketing\_spend} \\
& + 33.649 \times \text{footfall} \\
& - 39,725.491 \times \text{avg\_discount\_pct} \\
& + 3,015.917 \times \text{inventory\_availability\_pct} \\
& - 3,338.623 \times \text{competitor\_distance\_km} \\
& + 11,594.413 \times \text{customer\_rating} \\
& + 14,140.835 \times \text{holiday\_flag} \\
& - 25,123.236 \times \text{store\_type\_High\_Street} \\
& - 11,922.969 \times \text{store\_type\_Mall} \\
& - 44,035.554 \times \text{store\_type\_Residential} \\
& + 25,292.547 \times \text{region\_West} \\
& + 10,524.282 \times \text{region\_North} \\
& + 20,067.813 \times \text{region\_South}
\end{aligned}$$

* **Explanatory Power ($R^2$):** $85.26\%$
* **Adjusted R-squared ($R^2_{adj}$):** $84.63\%$
* **Model Observations (N):** 320
* **F-Statistic:** 135.25 ($p < 0.001$)

---

## 3. Explanation of Multiple Regression Coefficients

* **Intercept (\$109,801.77):** The predicted monthly sales for a store with zero marketing spend, zero footfall, 0% discount, 0% inventory availability, a competitor distance of 0 km, a customer rating of 0, no holidays, located in the **East** region, and categorized as an **Airport** store type. (Note: Since some zero values like 0% inventory or 0 rating are physically impossible, the intercept functions primarily as a mathematical baseline).
* **marketing_spend (\$1.217):** Controlling for other variables, every \$1 increase in marketing spend increases monthly sales by **\$1.22** (Highly Significant, $p < 0.001$).
* **footfall (\$33.649):** Controlling for other variables, every additional visitor increases sales by **\$33.65** (Highly Significant, $p < 0.001$).
* **avg_discount_pct (-\$39,725.49):** A 1 percentage point increase in average discount (e.g. from 12% to 13%, represented as an increase of 0.01) is associated with a decrease of **\$397.25** in monthly sales. This effect is **not statistically significant** ($p = 0.248 > 0.05$). Slicing prices does not drive sales growth when controlling for footfall and marketing.
* **inventory_availability_pct (\$3,015.92):** For every 1 percentage point increase in product inventory availability (scale of 0-100), monthly sales increase by **\$3,015.92** (Highly Significant, $p < 0.001$). This highlights that having products on shelves is a massive sales driver.
* **competitor_distance_km (-\$3,338.62):** For every 1 km increase in distance to the nearest competitor, monthly sales decrease by **\$3,338.62** (Highly Significant, $p < 0.001$). This indicates **agglomeration/clustering benefits**: stores located closer to competitors (such as in busy shopping hubs or retail districts) generate higher sales volume than isolated stores.
* **customer_rating (\$11,594.41):** For every 1-point increase in average customer rating (e.g. 3.0 to 4.0), monthly sales increase by **\$11,594.41** (Significant, $p = 0.0097 < 0.01$).
* **holiday_flag (\$14,140.83):** Stores experience an average increase of **\$14,140.83** in sales during months with major holidays (Significant, $p = 0.0233 < 0.05$).

---

## 4. Explanation of Dummy Variables & Reference Categories

Categorical variables are converted into binary flags (0 or 1). To avoid perfect multicollinearity (which makes regression unsolvable due to the "dummy variable trap"), we omit one category from each variable to act as the **reference category**. The baseline effects of these reference categories are captured by the model's intercept.

### Store Type dummies (Reference Category: `Airport`):
* **`store_type_High Street` (-\$25,123.24):** Controlling for other variables, High Street stores sell \$25,123.24 less per month than Airport stores (Significant, $p = 0.0043 < 0.01$).
* **`store_type_Mall` (-\$11,922.97):** Mall stores sell \$11,922.97 less than Airport stores, but this difference is **not statistically significant** ($p = 0.190 > 0.05$). Mall stores perform comparably to Airport stores.
* **`store_type_Residential` (-\$44,035.55):** Residential stores sell \$44,035.55 less per month than Airport stores (Highly Significant, $p < 0.001$).

### Region dummies (Reference Category: `East`):
* **`region_West` (+\$25,292.55):** West region stores sell \$25,292.55 more per month than East region stores (Highly Significant, $p < 0.001$).
* **`region_North` (+\$10,524.28):** North region stores sell \$10,524.28 more than East region stores, but this is **not statistically significant** ($p = 0.115 > 0.05$).
* **`region_South` (+\$20,067.81):** South region stores sell \$20,067.81 more per month than East region stores (Significant, $p = 0.003 < 0.01$).

---

## 5. Final Model Selection & Rationale

We select the **Multiple Linear Regression Model** as our final analytical tool.

### Rationale:
1. **Explanatory Power:** The simple models explain either 16.7% (marketing) or 73.6% (footfall) of sales variance. The multiple regression model explains **85.26%** of the variance, giving a much more complete picture of the business.
2. **Control of Confounding Variables:** In simple regression, the coefficient of marketing spend was \$2.13. In multiple regression, it fell to \$1.22 because we controlled for footfall. Leaving out footfall overestimates the return on marketing spend because marketing increases footfall. A multiple regression model prevents this **omitted variable bias**.
3. **Simultaneous Decision Support:** It allows leadership to model the trade-offs of changing marketing spend, inventory levels, store locations, and region reallocations all at once, whereas simple models can only analyze one variable in isolation.
