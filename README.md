# E-commerce Sales Dashboard (Power BI)

A four-page Power BI report that analyses three years (2023–2025) of e-commerce sales, products, customers, payments and refunds.

> The data is **synthetic** and describes a fictional business. This is a practice project.

## Report pages

| Page | Focus |
|---|---|
| Executive Overview | Net sales, gross profit, orders, average order value, margin |
| Product Performance | Sales and profit by category, product leaderboard |
| Customer Insights | Active customers, acquisition channels, segments, countries |
| Payments & Refunds | Refund reasons and trend, payment failure rate |

Every page can be filtered by year, country and customer segment.

## Key figures

| Metric | Value |
|---|---|
| Gross sales | $58.72M |
| Refunds | $3.13M |
| Net sales | $55.59M |
| Gross profit | $29.60M |
| Gross margin | 50.4% |
| Orders (excluding cancelled) | 97,024 |
| Average order value | $605 |
| Refund rate | 5.3% |
| Payment failure rate | 7.9% |

## Data model

Source tables: Customers (20,000), Products (1,200), Orders (100,000), Order Items (237,537), Payments (105,388) and Refunds (7,910), plus a Date table and a table of DAX measures.

## Metric definitions

- **Gross sales:** line totals of non-cancelled orders, excluding tax and shipping.
- **Net sales:** gross sales minus refunds, with the tax and shipping share removed from refunds.
- **Gross profit:** gross sales minus product cost, before refunds.
- Date filters and monthly trends use the order date.

## Tools

Power BI Desktop, Power Query (M), DAX

## How to run

1. Clone or download this repository to `C:\EcommerceDashboard`.
2. Open `Ecommerce.pbip` in a recent version of Power BI Desktop.
3. Click **Home → Refresh**.

If you use a different folder, go to **Home → Transform data → Edit parameters** and set `DataFolder` to your `data` folder path, ending with `\`.

## Data credit

Analytics Engineering, [Ecommerce Sales & Returns Dataset v1.0.2](https://www.analyticsengineering.com/datasets/ecommerce-sales), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
