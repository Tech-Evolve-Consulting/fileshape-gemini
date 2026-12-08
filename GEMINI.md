# Fileshape

The `fileshape` MCP server exposes the files the user added at https://fileshape.app, each cleaned into a table (header row found, amounts as numbers, dates as ISO YYYY-MM-DD).

- Tools are read-only: `list_files`, `describe`, `get_rows`, `search`, `filter`, `aggregate`, `distinct`.
- `aggregate` computes totals, counts, averages, medians and percentiles over every matching row.
- Each row has `_row` (its position in the file) and PDF rows have `_page`.
- `describe` may include `owner_notes`, written by the file's owner about the file.
- Masked columns show only the last characters; hidden columns are not in the data.
- With no files, the user can add one at https://fileshape.app/account/datasets.
