
# Duka Electronics H1 2026 Dashboard (Looker Studio)

**Live dashboard (public link):** https://datastudio.google.com/reporting/99c83819-8b51-4eee-8b12-5d615861b295

## Screenshots

![Dashboard overview: scorecards and monthly trend](screenshots/dashboard_overview.png)

![Dashboard breakdowns and filter controls](screenshots/dashboard_breakdowns.png)

## What the dashboard shows

- **Scorecards:** total revenue (KES), number of orders, average order value (KES).
- **Trend:** monthly revenue line chart (January to June 2026).
- **Breakdowns:** revenue by branch, by product and by channel (bar charts).
- **Filter controls:** date range, branch, product and channel drop-downs, so a viewer can slice every chart.

## Data source

`data/duka_sales_enriched.csv`, created by `board_report.ipynb` (columns: order_id, order_date, month_name, branch, product, channel, quantity, unit_price, revenue). Revenue = quantity x unit_price, in KES.

## How it was built

1. Upload `data/duka_sales_enriched.csv` to Google Sheets.
2. In Looker Studio, create a blank report and add the Google Sheet as the data source. Set `order_date` to type Date (YYYYMMDD) and `revenue` to Number.
3. Add three scorecards: SUM of revenue, COUNT of order_id, AVG of revenue.
4. Add a time series chart (dimension: order_date, granularity Month; metric: SUM of revenue).
5. Add bar charts for branch, product and channel (metric: SUM of revenue, sorted descending).
6. Add filter controls: a date range control and drop-down lists for branch, product and channel.
7. Use one accent colour and grey, give every chart a descriptive title, and label units (KES).
8. Share, then set access to "Anyone with the link can view", and paste the link above.
