# Where did the profit go?

Power BI case study for a fictional homeware online store, 2024 and 2025.

**The data is synthetic.** It was generated with Python for this portfolio project. The company, customers and orders are not real. The profit problem and the data quality errors were built in on purpose, to practise a realistic analysis.

![Overview page of the dashboard](../assets/online-store/1-overview.png)

- [Read the case study](https://nilookhodadadi.github.io/projects/online-store-profit.html)
- [Power BI file](online-store-profit.pbix)
- [Dashboard as a PDF](online-store-profit.pdf)

I built the model and dashboard in Power BI Desktop with step-by-step guidance from Claude, an AI assistant.

## Business problem

Net sales grew in 2025, but profit fell. Management wants to know why, and what to change first.

## Business questions

1. How much did net sales, profit and profit margin change?
2. When did profit fall below last year?
3. Which part of the profit calculation took the most profit: discounts, product cost, shipping or returns?
4. Where is each problem concentrated: channel, category or discount level?
5. Do the cleaned sales match the finance ledger?
6. What should the company do first, and what is it worth?

## Files in `raw-data`

| File | One row is | Rows |
|---|---|---|
| sales_2024.csv | one product line in an order | 9,278 |
| sales_2025.csv | one product line in an order | 11,246 |
| product_costs.csv | one product, with a cost column per year | 40 |
| returns.csv | one returned order line | 1,142 |
| products.csv | one product | 41 |
| customers.csv | one customer | 4,225 |
| finance_net_sales.csv | one month of net sales from the finance ledger | 24 |

Row counts include the duplicates and test rows that need cleaning.

## Columns that need explaining

| Column | Meaning |
|---|---|
| discount | share of the list price taken off; blank means no discount |
| shipping_cost | what the store paid the carrier for that line, in dollars |
| refund_amount | money given back to the customer |
| handling_cost | cost of processing the return |
| recovered_value | cost value of goods put back into stock; 0 if damaged |

## Definitions

- Net Sales = quantity x unit price - discount. Refunds are not deducted here; they are part of Return Cost.
- Return Cost = refund amount + handling cost - recovered value
- Profit = Net Sales - Product Cost - Shipping Cost - Return Cost

Profit here is a contribution profit. Salaries, rent, marketing and marketplace fees are not in the data. Returns are counted in the year of the original order.

## Reconciliation

The cleaned sales match the finance ledger in 23 of 24 months. In August 2025 the ledger is $900.00 lower ($83,419.20 against $84,319.20). The two figures have the same digits with two swapped, which suggests a typing error in the ledger. The sales data was not changed to hide the difference.

## Discount cap simulator

The simulator estimates the profit effect of capping Marketplace discounts. The user sets the cap and the share of affected sales that would be lost. It assumes that lost sales also remove their costs, and that returned items bring no extra revenue. It is an estimate, not a forecast.
