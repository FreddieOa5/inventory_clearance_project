# Clear 751 SKUs: Represents a total profit of €446k

Python(NumPy, Pandas, Matplotlib), SQL

**Executive Summary**
This report summarizes the inventory clearance recommendations for all product types.
A total of 751 of products require clearance, indicating action is necessary to reduce holding costs. A total of 427 can be sold at a discount to optimize profitability.The remaining SKUs fall into the action category, allowing a more strategic approach. By following this strategy we could expect a profit of 5,440,290 $ in total.


 **My recommendation to the COO:** Clear 751 SkU's immediately, discount 49 SKU's at 40% discount, 108 SKU's at 25% discount, 243 SKU's at 15% discount and 27 SKU's at 10% discount.


 ## Decisions to answer 
 LogiMax’s Decision Rule
• If the profit at full price is zero or positive, the SKU is OK.
• If the profit at full price is negative, compare the clearance revenue with the profit at each discount level, and choose the option that gives the most: Clearance, or Discount at that level

### 1. Clear 751 SKUs: Represents a total profit of €446k
![Total Profit and Count by Decision](images/Inventory_clearance_spain.png)

The analysis identified 751 SKUs worth €446,175 that require clearance. A further 427 SKUs can be sold at a discount, with 49 SKUs at 40%, 108 at 25%, 243 at 15%, and 27 at 10%. At today's value, the company's total profit until inventory reaches zero will be €3,235,229. With the clearance and discount strategy, total profit will amount to €5,440,290.


### 2. The number of SKUs for each decision (Clearance, Discount, OK)
![SKU's Decisions by Product Category](images/clearance_table.png)
![Total Profit & Count Summary](images/total_profit_count_summary.png)

The analysis compared product categories A–Z based on the number of SKUs marked for discount, clearance, or OK. Category **I** had the highest number of SKUs marked for clearance, followed by categories **A** and **F**. Category **C** had the highest number of SKUs marked for discount, while category **W** had the highest number of SKUs marked as OK. The results show differences in inventory status across the product categories, with some categories having more SKUs requiring clearance or discounts than others.

## Recommendation

| Priority | Action | Expected impact |
| --- | --- | --- |
| 1 | Clear 751 SkU's on clearances | Generate € 446k in profit for cleared SKUs | Categories I, A, and F have the highest number of SKUs marked for clearance. This helps identify where clearance activity should be focused. |
| 2 | Target discount decisions for 427 SKUs |  Generate € 289k in profit from SKU's on discount | Category C has the highest number of SKUs marked for discount. This helps identify where discounted sales are most relevant. |


## Assumptions, limits and what needs further investigation

**Business inputs**

- The time value of money uses an annual rate of 3%.
- Percentage of SKUs that lose money is  23.56 %

**Assumptions**

- Each month, LogiMax sells the average monthly sales until the stock runs out. In
the last month, it can only sell the units it has left.
- At a discount, monthly sales go up by the uplift of the SKU’s group, and the price
goes down by the discount. Both stay the same until the stock runs out.
- Holding cost is paid each month on the units in stock at the start of that month.It covers storage, handling and the risk of damage or obsolescence. The cost ofthe money tied up in stock is not part of it: the 3% rate takes care of that.
- At clearance, all units are sold today, so there is no holding cost and nothing to
discount.
- There are no other costs or revenues: no new purchases and no extra transport
or handling costs

**Limits**

- All lifts i.e. sales increase based on the discount category are forecasted not actual historic demand

**What needs further investigation**
- What happens when expected sales from the discount strategy does not improve
## About the data

From a supply chain database(M1_T3_clearance_spain.db) consisting of 2 tables i.e. products and stock and a market research data of the discounts for all product catogories.
