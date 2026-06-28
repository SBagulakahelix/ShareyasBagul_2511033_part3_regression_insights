# Strategic Business Recommendation Memo (Part 3)

**To:** Executive Leadership Team  
**From:** Business Analyst  
**Date:** June 23, 2026  
**Subject:** Store Sales Performance Driver Analysis & Strategic Resource Allocation  
**Student Name:** Shreyas Bagul  
**Student ID:** 2511033  

---

## 1. Executive Summary

We conducted a multiple linear regression analysis across 80 retail stores over 4 months (N = 320) to identify the drivers of monthly sales. The final model explains **85.26%** of store sales variation. 

Our findings indicate that **Footfall** and **Inventory Availability** are the primary operational drivers of sales, while **Marketing Spend** has a positive and significant return. Crucially, **Average Discount Percentage** is **not statistically significant**; discounting does not show a reliable association with sales volume once other variables are controlled. We recommend prioritizing inventory availability, expanding stores in the West and South regions, and stopping broad price-slashing promotions.

---

## 2. Key Findings & Regression Evidence

Our recommendations are backed by the following OLS regression evidence:

1. **Footfall (Customer Traffic):** Every additional visitor is associated with **+\$33.65** in monthly sales ($p < 0.001$). This is the single largest driver of revenue volume.
2. **Inventory Availability:** Every 1 percentage point increase in inventory availability (e.g. from 88% to 89%) is associated with **+\$3,015.92** in monthly sales ($p < 0.001$). If a store goes from 85% availability to 95%, monthly sales are predicted to increase by **\$30,159.20**.
3. **Marketing Spend:** Every \$1 invested in marketing spend generates **+\$1.22** in net monthly sales ($p < 0.001$). This represents a profitable, positive ROI.
4. **Competitor Proximity:** Every 1 km increase in competitor distance is associated with a **decrease** of **-\$3,338.62** in sales ($p < 0.001$). Stores located closer to competitors sell more.
5. **Customer Ratings:** A 1-point increase in customer rating (e.g. 3.2 to 4.2) is associated with **+\$11,594.41** in sales ($p = 0.0097 < 0.01$).
6. **Average Discount % (Discounting Risk):** Average discount is **not statistically significant** ($p = 0.248$). Slicing prices does not lead to a statistically detectable increase in monthly sales volume.

---

## 3. Strategic Action Plan for Leadership

Based on the regression evidence, we recommend the following business actions:

### Operational Allocation
* **Prioritize Inventory Availability over Price Discounts:** Rather than running discount campaigns to drive sales, allocate capital to supply chain and inventory management. Moving inventory availability from the current average of 88.3% to 95% across the 80 stores would generate approximately **\$20,200 in monthly sales per store** (\$1.6M per month across the chain).
* **Maintain and Optimize Marketing Spend:** Marketing spend yields a profitable \$1.22 return per dollar spent. Leadership should maintain marketing spend, but verify that it translates into footfall, which is the main sales driver.
* **Service Quality Program:** Since customer ratings have a significant impact (\$11,594.41 per point), implement staff training programs and store cleanliness checks to improve customer satisfaction.

### Real Estate & Store Format Strategy
* **Prioritize West and South Regions:** West region stores sell **\$25,292.55** more per month, and South region stores sell **\$20,067.81** more than East region stores (controlling for all other variables). Target these regions for new store openings.
* **Clustering Store Locations:** Since stores closer to competitors perform better (agglomeration effect), leadership should prioritize locations in established retail clusters, shopping malls, and shopping hubs, rather than opening isolated residential stores. Residential stores sell **\$44,035.55 less** per month than Airport stores.

---

## 4. Key Variables to Focus on vs. Not Over-Interpreting

* **Focus On:** **Inventory Availability**, **Footfall**, and **Customer Ratings**. These are highly significant, positive variables that are directly under management's control.
* **Do Not Over-Interpret:** 
  * **Average Discount %:** Do not assume that increasing discounts will boost sales volume. The p-value of 0.248 shows that the relationship is weak and statistically unreliable.
  * **Holiday Flag:** While holidays show a positive boost of **+\$14,140.83**, this is seasonal and outside management's control. Do not judge store performance based on holiday-month boosts.
  * **Store Type Dummies:** High Street (-\$25k) and Residential (-\$44k) store types lag baseline Airport stores, but this baseline represents premium travel hubs. Do not penalize residential store managers; instead, adjust their targets to reflect their lower baseline potential.

---

## 5. Association vs. Causation & Risks

Leadership must keep the following warnings and limitations in mind:

### Association does not prove Causation
* A regression model shows **statistical association** (correlation) between variables, but it **does not automatically prove causation**. 
* *Example:* Our model shows competitor distance is negatively associated with sales (closer competitors = higher sales). This does not mean that inviting a competitor to open next door will cause our sales to go up. Rather, it indicates that competitors choose locations in high-traffic shopping districts, and our stores benefit from being in those same districts.
* *Example:* Marketing spend has a coefficient of \$1.22. However, simply throwing money at marketing without a clear message may not cause sales to rise. Marketing acts as an associate driver, but execution quality is key.

### Risks and Limitations
* **Model Under-specification:** Our model explains 85.26% of sales variance, leaving 14.74% unexplained. This unexplained part contains elements like local manager competence, store layout, local roadworks, and fashion trends.
* **Data Scale Constraints:** We only have 4 months of historical data (Jan-Apr 2025). The data does not capture full annual seasonality (such as Christmas or back-to-school periods).
* **Data Imputation:** 14 records contained missing competitor distance or customer rating values. While we filled them using store averages, this is an estimation.
