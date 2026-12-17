<!-- SCREENSHOT: paste a screenshot of the worksheets here, e.g. ![Sales and complaints](tableau-worksheets.png) -->

# Sales and Complaint Analysis (Tableau)

Two Tableau workbooks: one on sales orders, one on financial consumer complaints. Each is a set of worksheets built on a single data source and saved as a packaged workbook, so the data travels inside the file.

## The two workbooks

### `Sales Dashboard.twbx`

Built on the Superstore Canada sample orders workbook - the standard Tableau teaching dataset of orders, customers, segments, shipping and regions.

Worksheets:

- **Bar Chart** - sales by sub-category.
- **Stacked Bar Chart** - sales by segment.
- **Line Chart** - sales over order date.
- **Pie Chart** - a pie view of the sales measure.
- **Symbol Map** and **Sheet 7** - orders plotted by latitude and longitude.
- **Hierarchy** - region and state drill-down with measures.
- **Test Table** - measures by state, a working sheet.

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

Each workbook is a set of worksheets rather than one assembled dashboard.

## Opening them

Both files are packaged Tableau workbooks (`.twbx`), so the data is inside them. They need **Tableau Desktop, Tableau Public or Tableau Reader** to open - a browser cannot render them.

## Files

- `Sales Dashboard.twbx`
- `Financial Consumer Complaints.twbx`

## Tools

Tableau: bar, stacked bar, line, pie and map views, calculated measures, hierarchy drill-downs and measure names.
