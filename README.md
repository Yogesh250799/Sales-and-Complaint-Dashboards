![Sales dashboard](sales-dashboard.jpg)

![Financial complaints dashboard](complaints-dashboard.jpg)

# Sales and Complaint Analysis (Tableau)

Two Tableau dashboards on two different datasets: sales orders, and financial consumer complaints. Each is a packaged workbook (`.twbx`), so the data travels inside the file.

## Sales dashboard

`Sales Dashboard.twbx`, built on the Superstore sample orders dataset - the standard Tableau teaching data of orders, customers, segments, shipping and regions. Six views on one page: sales by sub-category (bar), sales by segment (stacked bar), a region-and-state hierarchy with profit and sales for each state, sales by month of order date from 2014 to 2018 (line), share of sales by region (pie), and orders plotted across the United States (symbol map).

## Financial complaints dashboard

`Financial Consumer Complaints.twbx`, built on a financial consumer complaints dataset: complaint ID, date submitted, product and sub-product, issue and sub-issue, company, state, tags, how it was submitted and the company's response. Four KPI cards across the top - total complaints 75,513, timely response 98.1%, in progress 283, resolved at no cost 84.5% - with a state filter for the whole page. Below them: complaints by issue, complaints by the channel they came in through, complaints by product, and a donut of the disputed share.

## Opening them

Both files are packaged Tableau workbooks (`.twbx`), so the data is inside them. They need **Tableau Desktop, Tableau Public or Tableau Reader** to open - a browser cannot render them.

## Files

- `Sales Dashboard.twbx`
- `Financial Consumer Complaints.twbx`

## Tools

Tableau: bar, stacked bar, line, pie and map views, calculated fields, hierarchy drill-downs and dashboard actions.
