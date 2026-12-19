# Sales Performance Analysis - Power BI

![Dashboard Overview](images/Home-Page.png)
## 1. Business Question & Dataset
- **Objective:** Analyze sales and profit performance to identify top- and under-performing products and branches.
- **Dataset:** This report provides a comprehensive analysis of the store’s sales data over a two-year period, with the aim of identifying the true sources of profit and loss, and formulating actionable recommendations to improve profitability.
- **Tools:** Power BI, Power Query, DAX.

## 2. Data Cleaning & Modeling
- Handled null values, removed duplicates, and standardized data types in Power Query.
- Connected tables and built core measures (such as total sales, profit margin, and growth rate).

## 3. Key Insights & Recommendations
- **A key observation:** Although the store generates substantial sales—approaching $27 million—its net profit margin is no more than 0.73%. This is a fragile figure, leaving the store vulnerable to losses should there be even a slight decline in prices, an increase in costs, or the introduction of discounts.
- **Insight 1:** The "Office Supplies" category is the sole source of genuine profit for the store, yielding a profit margin of +7.4% on $12.19 million in sales. In contrast, the "Furniture" and "Technology" categories both record a net loss, despite generating combined sales exceeding $14.6 million.
In other words, were it not for the Office Supplies category, the entire store would be operating at a loss. The profit surplus it generates covers the losses incurred by the other two categories, leaving a slim net margin for the store as a whole.
- **Insight 2:** Discounts are the primary cause of losses. Orders with no discounts generate a net profit of $2.38 million on their own. Once a discount exceeds the 10–15% threshold, profit turns into a loss; this loss intensifies sharply in the 31–50% range, reaching -$1.10 million—the single largest source of loss in the entire dataset.
- **Recommendation:** 1- Immediately review the discount policy—establish a maximum discount cap (10–15%) for the "Furniture" and "Technology" categories, and require managerial approval—or specific conditions related to order volume or strategic client status—for any discounts exceeding this limit.
                      2- Invest in the growth of the "Office Supplies" category, as it serves as the primary, most stable profit driver for the store.
## 4. Project Files
- [View Report as PDF](Power-BI-Project.pdf)
- [Original Project File](Power-BI-Project.pbix)
