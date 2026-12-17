![Sales dashboard](sales-dashboard.jpg)

# Sales and Complaint Analysis (Tableau)

Two Tableau workbooks: one on sales orders, one on financial consumer complaints. Each is built on a single data source and saved as a packaged workbook, so the data travels inside the file.

## The two workbooks

### `Sales Dashboard.twbx`

Built on the Superstore sample orders dataset - the standard Tableau teaching data of orders, customers, segments, shipping and regions.

The dashboard gathers these views on one page:

- **Bar Chart** - sales by sub-category.
- **Stacked Bar Chart** - sales by segment: Consumer, Corporate and Home Office.
- **Hierarchy** - region and state, with profit and sales for each state.
- **Line Chart** - sales by month of order date, 2014 to 2018.
- **Pie Chart** - share of sales by region.
- **Symbol Map** - orders plotted across the United States.

### `Financial Consumer Complaints.twbx`

Built on a financial consumer complaints dataset: complaint ID, date submitted, product and sub-product, issue and sub-issue, company, state, tags, how it was submitted, and the company's response.

Worksheets:

- **Total Complaints** - complaint count over time.
- **Complaints By Product** - complaints per product.
- **Complaints By Issue** - complaints per issue.
- **Complaints By Media** and **Complaints By Media 1** - complaints by the channel they were submitted through.
- **Timely Response** and **Resolved at no Cost** - response measures.
- **% Consumer Disputed** - share of complaints disputed, as a pie.
- **In Progress** - complaints still open.

## Opening them

Both files are packaged Tableau workbooks (`.twbx`), so the data is inside them. They need **Tableau Desktop, Tableau Public or Tableau Reader** to open - a browser cannot render them.

## Files

- `Sales Dashboard.twbx`
- `Financial Consumer Complaints.twbx`

## Tools

Tableau: bar, stacked bar, line, pie and map views, calculated measures, hierarchy drill-downs and measure names.
