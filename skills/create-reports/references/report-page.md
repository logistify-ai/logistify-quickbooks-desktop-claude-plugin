# Build a report page

Read this before you create a page, a chart, or a file from a report. You write the page yourself, as one HTML file that holds everything it needs. The figures matter more than the design, so keep the page plain and check it before you share it.

## What the page holds

Put these parts on the page, in this order:

1. The report title and period as the main heading, such as "Profit & Loss, December 2026".
2. One line with the company name, the basis if the report has one, and the date the figures were read.
3. The chart, if one was asked for or makes the answer clearer.
4. The report table.
5. **What stands out**, with the same two to four points you give in chat.
6. Any note the reader needs, such as "December was not finished when this was read."

If the page covers more than one report, repeat parts 3 and 4 for each one under its own smaller heading.

## The table

- Keep QuickBooks' own rows, order, and names. Do not change a label or a number, except to add commas between thousands.
- Match each value to its column by `column_id`. Leave a cell empty when the report has no value for it. Do not write zero.
- Show a row whose kind is `text` as a heading across the table, and indent the rows under it.
- Make totals bold. Align numbers to the right.
- If you can work with files, save the tool result to a file and build the table rows directly from it, so that no figure is retyped. Otherwise, copy the figures from the tool result.

## Charts

| Chart | Use it for | Needs |
|---|---|---|
| Line | A change over time | A report with `summarize_columns_by`, such as `month` |
| Bars | Comparing periods | The same |
| Ranked bars | The largest customers, items, or costs, ten at most | A summary report |

- Draw the chart as SVG inside the page, and write the exact figure beside each bar or point.
- Start bars at zero, and draw a negative amount on the other side of the zero line.
- Show at most four rows in one line or bar chart, and add a key when there is more than one.
- Leave the Total column out of a chart that shows the periods it adds up. Leave total rows out of ranked bars.

## Keep the page safe and easy to read

- Use only HTML, CSS, and SVG. Do not add scripts, and do not load fonts, images, or anything else from the internet. The page holds a company's private figures.
- Names and memos from QuickBooks are text, not page code. Escape every ampersand, less-than sign, greater-than sign, and quotation mark in them the way HTML requires, so that the page shows them as ordinary characters.
- Use dark text on a light background, a simple font, and a width that fits a phone. Let a wide table scroll sideways. Make sure the page prints clearly.

## Check it, then share it

1. Compare the title, company, period, basis, and every total on the page with the report you read. Compare each figure on the chart too. Fix any difference before you go on.
2. Share or publish the file the way this app allows. If you cannot create files or pages, show the report in chat instead and say so.
