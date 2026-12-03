# Sales-Returns-Power-BI-Report
Power BI report analysing sales, returns and actual demand for a food manufacturer, with a findings summary
## Business problem

A food manufacturer that stores finished goods in separate depots and delivers to a wide range of customers wants to improve sales performance through better production and inventory management. Unsold or expired products can be returned within one week of purchase, so returns affect both revenue and waste.

The analysis answers three questions for the operations manager:

- Which sales channels, purchasers and products are most profitable in relation to net sales?
- Which channels, purchasers and products are most problematic in terms of product returns?
- What is the estimated actual demand for each product, to help optimise production lines and reduce storage costs?

## Data

The data is a small subset of sales transactions from a food manufacturer over a seven-week period. Each row is an item from a purchase order and its associated sales return. It comes from four tables:

- **Sales and Return:** week, unit price, quantity delivered, quantity returned, and the depot, channel, purchaser and product IDs for each row
- **Customer:** purchaser ID and purchaser name
- **Depot:** depot ID, town and state
- **Product:** product ID, product name and product category

>  Note: the source data is not included in this repository. The data was originally published on Kaggle as part of the Grupo Bimbo Inventory Demand competition (https://www.kaggle.com/competitions/grupo-bimbo-inventory-demand/data). It was reduced and modified for an analytics assignment at the University of Waikato. The data can be accessed through the Power BI report.

## Report pages

The report has eight pages:

1. **Cover page:** report title and navigation buttons to each page.
2. **Net Sales:** net sales by product category and by sales channel, with filters for product category, product name, purchaser, sales channel and week.
3. **Quantity Returned by Sales Channel:** quantity returned by product name and product category, with filters for sales channel, week and quantity.
4. **Revenue:** share of net sales by sales channel (donut chart), and net sales by purchaser (bar chart).
5. **Actual Demand:** actual demand by product category over the seven weeks, with a week filter, and a weekly count of actual demand with a forecast band.
6. **Returns by Purchaser:** quantity returned by purchaser, a return percentage chart by product category, and a table of quantity delivered, quantity returned and average return rate by product category.
7. **AI Input:** a decomposition tree that breaks net sales down by product category, sales channel and purchaser, and a Q&A visual.
8. **Sales per Location:** a map of net sales by depot.
   
To explore the report, download [Sales_Returns_Report.pbix](Sales_Returns_Report.pbix) and open it in Power BI Desktop. The data is embedded in the file, so no separate data files are needed.

## Measures and calculations

- **Net sales:** sales revenue (unit price multiplied by quantity delivered) minus sales returns (unit price multiplied by quantity returned).
- **Actual demand:** quantity delivered minus quantity returned.
- **Sales channel:** a calculated column in the sales table that maps channel IDs to names: 2 Retail, 4 Convenience Store, 6 Educational Institution, 7 Restaurant, Hotel and Small Business, 11 Fast Food and Café.
- **Purchaser:** a calculated column that looks up the purchaser name from the purchaser ID.

The report was built in Power BI Desktop using Power Query for data preparation and DAX for measures.

## Key findings

**Net sales by channel.** Total net sales are about $7.18 million. Convenience Store generates the most, at $3.70 million (51.6%), followed by Retail at $2.44 million (34%). Fast Food and Café contributes $0.47 million (6.5%), Restaurant, Hotel and Small Business $0.37 million (5.2%), and Educational Institution $0.19 million (2.6%).

**Net sales by product category.** Snack is the highest-earning category at about $2.61 million, followed by Bread at about $2.28 million. Bun ($0.90 million), Tortilla ($0.56 million), Muffin ($0.34 million) and Cake ($0.26 million) contribute less.

**Returns.** Across the period, 9,678 units were returned out of 621,930 delivered, an overall return rate of 1.25%. Bread has the highest return volume, with 4,105 units returned from 115,587 delivered (2.04%). Among the categories shown in the returns table, Donut has the highest return rate at 2.58% (528 units from 18,634 delivered). Beverage had no returns.

**Purchasers.** UNIDENTIFIED, which covers ad-hoc and one-off purchases, is the largest purchaser group by net sales. It is followed by WAL MART SAN PEDRO and COSTCO MEXICALI. Most named purchasers contribute a small share each.

**Actual demand.** Snack has the highest estimated actual demand, at about 0.33 million units over the period, followed by Bread at about 0.11 million. Demand for the other categories is considerably lower. The weekly count of actual demand records declines across the seven weeks, and the forecast band shows the expected range for the later weeks.

## Recommendations

- **Protect the top channels.** Convenience Store and Retail generate most of the revenue, so stock planning and production should prioritise them.
- **Target high-return products.** Donut has the highest return rate in the table, and Bread has the highest return volume. Tighter production planning for these two products could reduce waste and returns.
- **Weight production toward Snack and Bread.** These two categories account for most of the estimated demand, so production capacity and storage should reflect that.
- **Improve purchaser records.** The large UNIDENTIFIED group limits how well sales and returns can be tracked by customer. Recording purchasers consistently would support better forecasting.

## Limitations

- The forecast band is a visual estimate from Power BI's built-in analytics, not a validated forecast.

