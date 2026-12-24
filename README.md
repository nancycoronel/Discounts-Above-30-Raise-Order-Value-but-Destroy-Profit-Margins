# Discounts Above 30% Raise Order Value but Destroy Profit Margins
I analyzed the Caze Retail Company dataset from 2020–2023 to evaluate whether high discounts of 30% or more lead to bigger orders or do they only reduce profit margin? 

# Project Background
I analyzed the Caze Retail Company dataset from 2020–2023 to evaluate whether high discounts of 30% or more lead to bigger orders or do they only reduce profit margin? The analysis focused on weighted average discount, orders and products to identify where discounts work and where they fail. The Caze Retail Company had encountered a total of 50K order lines with 24,928 unique orders with an average weighted discount of 13.8%. The available Caze Retail Company spans through various dimensions and metrics, including, sales, margin, profit, and product category by discount.

Reporting to the Chief Financial Officer, an in depth analysis was conducted to evaluate Caze Retail Company discount performance over several years (2020 - 2023) across orders and product categories. This review provides insights that pricing analysts can utilize to make informed decisions to optimize discounts and enhance Caze Retail targeted sales and margin performance.

The key insights and recommendations focus on the following areas. 
1. AOV – Identify if high discounts lead to higher order value without jeopardizing margins to inform strategic discount decisions.
2. Orders – Analyzing how order volume changes across discount groups and how that affects margins.
3. Margin Trends – Focusing on margins for certain weighted average discount, number of orders placed and AOV.
4. Weighted Discount –Identify what group of discounts sees impact on total orders, sales, AOV and healthy margins.

Targeted SQL queries regarding various business questions can be found here [Deep_Analysis](01_Deep_Analysis.sql).
An interactive Tableau dashboard used to report and explore discount trends can be found here [Interactive Dashboard](https://public.tableau.com/app/profile/nancy.coronel/viz/DiscountsAbove30RaiseOrderValuebutDestroyProfitMargins/finaldash).

# Data Structure & Initial Checks Dataset Structure and ERD (Entity Relationship Diagram)
Caze Retail database structure as seen below consists of four tables - 
- Orders with a total of 50K rows and 24,928 unique orders.
- Products with 1862 rows and 1844 unique products.
- Customers  3964 rows and unique customers.
- Location with 362 rows.
A description of the table is as follows:

<img width="522" height="610" alt="Untitled (1)" src="https://github.com/user-attachments/assets/5ab262cb-701e-4624-bd1a-a67ee830ac71" />

# Executive Summary
### Overview of Findings
Discounts of 30% or below drive the strongest results. Orders with 1-20% discounts generated the most sales ($5.06M) at an 18% margin and orders with no discount earned the highest margin (29%). Yet orders past 30%, see increase of order value specifically at 31-50%. While discounts past 30% margins fall quickly, from 1.1% at 21-30% to -22% at 31-50% and -97% above 50%. Average order value rises as discounts increase, peaking at $734 for 31-50%, but those larger value orders lose the company money, suggesting bigger baskets aren’t making up for the margin given away. Deeper discounts also don’t bring more orders or sales which are highest at 0% and 1-20%. Furniture is the most discount sensitive category (-8.1% margin at 21-30%), while Technology holds its margins better than the others (16.4%) while seeing its highest reach of order value at $869. The sections below explore these drivers and highlight opportunities to tighten discount limits. The overview page of the Caze Retail dashboard is shown below, with more examples throughout the report. The full interactive dashboard can be seen here.

<img width="1172" height="377" alt="30% executive" src="https://github.com/user-attachments/assets/3696abfb-f1d1-4aa9-81ab-08b2cc4347c4" />

# Insights Deep Dive
### Weighted Average Discount
1. Across all orders with discounts less than or equal to 30% have positive margins.
2. Discounts 20% or below bring in more sales.
  - Orders with 1-20% discounts generated the highest sales ($5.06M) at a healthy 18% margin and a $533 AOV. This suggests modest discounts can drive sales without losing money.
  - Orders with 0% discounts generated the second highest total sales ($3.9M) but the most orders at (9,818) and the highest margins at (29%). Suggesting orders with no discounts already drive high sales with the best margins with no need of discounting.
3. Discounts rise, order value increases while margins drop.
  - Orders with 21-50% discounts generated less in sales ($1.37M-$1.10M) on fewer orders (1,491-2,494) even though AOV is higher (548-734). Margins fell from 1.1% at 21-30% to -22% at 31-50%. Suggesting that the company is selling more or higher end products but is not seeing returns.
4. Discounts over 50% hurt the entire business.
  - Across all orders with discounts over 50%, not only brought in the least total sales of 0.28M but lost the most amount of profit than any discount group of about -$275K, a -97% margin. Technology being the exception of seeing it’s second higher order value group at $778.
5. This suggests discounts up to 30% are safe, while discounts above 30% do show increase in value order mainly in discounts ranging 31-50%, however slowly start to cost more in margin than they bring in sales.

<img width="1175" height="375" alt="scatter plot discounts" src="https://github.com/user-attachments/assets/12a09dc1-3344-4580-905e-f45e253bbf06" />

### AOV
1. Order value increases as discounts go up.
  - Overall orders receiving discounts of 31-50% saw the largest order value of $734.
    - Technology has the largest order value ($869) for orders getting discounts at 31-50% despite having less orders placed of only 602. 
2. Overall orders with discounts greater than 50% saw a large drop in order value at $176 - the lowest out of any discount group.
3. Across all orders with 0% discounts, they brought in the most orders at moderate order value $399.
4. As Discounts increase Margins decline.
  - Overall orders with no discounts start with moderate order value at $399 to $749 at 31-50% discounts to then dropping order value past 50% at $179.
  - Overall orders with discount 31-50% have a negative margin of -22% despite having the largest AOV ($734), suggesting that this range of discount results in purchases of higher value at margin cost.
    - Technology has the largest order value of $869 while having margins as low as -13%
    - Furniture has largest order value of $556 while margins fell at -34.1%

<img width="854" height="376" alt="discount bands AOV" src="https://github.com/user-attachments/assets/6adfb9f4-decb-4e3e-88b4-9cc5188cfc75" />

### Orders Performance:
1. Discounts less than or equal to 20% show higher order volume (0%:9791 & 1-20%:9479) despite sales and order value being lower than higher discount groups at (0: $399 & 1-20%: 535) suggesting that sales are being driven by orders with no to little discounts.
2. Office Supplies accounts for the largest share of orders at 20% or less discount at (15K) making about 80% of its orders. Discounting below 20% is also where it sees highest margins up to 29% and generates higher value orders of up to $222. 

### Margin Performance:
1. Overall orders with discounts of 30% or less keep healthy margins.
  - The majority of orders with discounts below 30% have high sales that progressively decrease both in sales and margins past the 30% decrease.
2. One order generated the highest order value at $84K with 0% discount at a healthy 26% margin.
3. Orders with discounts as high as 80% had margins as low as −278%, indicating substantial losses relative to its sales resulting in relatively small order value.
4. Technology gained the most profit at 0% discount at $605K and margins (32%) despite having a moderate order value at $562.
5. Office supplies orders receiving over 50% discount have the worst margins at -108% costing the business a big loss at -$182K while its order value falls to $94 from its peak at $222 at 21-30% discounts. 

<img width="1180" height="383" alt="category discountts" src="https://github.com/user-attachments/assets/8e303e56-154d-4f7f-9a06-f60ed3ae5614" />

# Recommendations:
Based on the uncovered insights, here are actionable points that the Caze Retail Company can take away from the analysis.

1. AOV: Don’t use discounts above 30% to lift order size. Orders at 31-50% are bigger value orders ($734) but they lose margin at -22% or $60 per order.
2. Orders: Discounts above 30% don’t bring more orders. Volume is highest at 0% and 1-20% (9,818 and 9,499) and falls to 1,491-2,494 above that.
3. Margin Trends: Stop discounts over 50% and require approval above 30%. The 50%+ group loses about $275K on only $0.28M in sales.
4. Weighted Discount: Set 30% as the default limit. Keep Furniture and Office Supplies at 20% to save margins instead of prioritizing higher value orders.

# Limitations:

1. Limited customer behavior insights: The analysis didn't explain why customers purchased more or whether discounts influenced repeat purchases.

2. No unit price or product cost data: The dataset didn't include unit price or cost information, so I couldn't determine whether low margins resulted from discounts or products that were already low-margin.

# Next Steps:
1. Look into which orders have negative profit margins and which products they carry the most, then do a price review on those products. They may be low priced, high cost items that are being given high discounts on top of already being unprofitable. Then look into how much of each product is sold to see whether these low priced, unprofitable items are driving orders but not bringing in enough sales to justify the impact.
