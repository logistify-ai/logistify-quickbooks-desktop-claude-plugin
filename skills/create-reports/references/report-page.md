# Build a report page

Read this before you create a page, a chart, or a file from a report. The template in `assets/report.html` already holds the layout, the tables, and the charts. You add only a title and the data, so nobody has to lay out the figures by hand.

## Steps

1. Save the page as one file with three parts, in this order:
   - a first line with the page's title: `<!doctype html><title>Profit & Loss, Demo Company, December 2026</title>`. Write `&` as `&amp;` and `<` as `&lt;` in the title;
   - the whole of `assets/report.html`, unchanged; and
   - the data below as JSON, then `</script>` on its own line. Inside the JSON, write every `<` as `\u003c`.
2. If you have a shell, save the tool result to a file and join the parts with a command, so no figure is retyped. Without one, copy the figures from the tool result and check every total against it afterward.
3. Share or publish the file the way this app allows. If you cannot create files or pages, show the report in chat instead and say so.

## The data

```json
{
  "title": "Profit & Loss, December 2026",
  "company": "Demo Company Limited",
  "read_on": "22 December 2026",
  "sections": [
    {
      "report": { "title": "…", "subtitle": "…", "basis": "accrual", "columns": [], "rows": [] },
      "chart": { "type": "bar", "title": "Income and net profit by month", "rows": ["Total Income", "Net Income"] }
    }
  ],
  "observations": ["Freight was the largest cost, at 345.00."],
  "notes": ["December was not finished when this was read."]
}
```

- `report` is the `report` object from the tool result. Copy `title`, `subtitle`, `basis`, `columns`, and `rows` exactly. Do not change a label or a number.
- Add one section for each report. Leave `chart` out when there is no chart.
- `observations` holds the points you would list under "What stands out".

## Charts

| `type` | Use it for | Needs |
|---|---|---|
| `line` | A change over time | A report with `summarize_columns_by`, such as `month` |
| `bar` | Comparing periods | The same |
| `ranked` | The largest customers, items, or costs | A summary report. `limit` sets how many, 10 if left out |

For `line` and `bar`, `rows` names the rows to draw, spelled exactly as in the report's first column, up to four. For `ranked`, leave `rows` out to use every ordinary row. The Total column is never drawn next to the periods it adds up.

Before you share the page, check that the title, company, period, and totals match the report you read.
