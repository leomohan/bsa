# Mo's Sales Dashboard

Upload Draft2Digital sales CSV exports and Amazon KDP Excel reports for a browser-local publishing dashboard. Files are parsed in the browser and are not uploaded.

The dashboard combines paid and free title counts across both platforms, reports KDP KENP activity from either the legacy `KENP Read` sheet or the current `KENP` sheet, and displays publisher revenue in USD. Paid title rankings default to revenue order, with a paid-unit sort option. KDP royalty currencies are converted using the latest available Frankfurter reference rates; D2D uses `Publisher Share USD (estimated)` when present, otherwise its local publisher share and currency. Non-USD conversion failures and unsupported currencies stop the analysis rather than presenting unconverted amounts as USD.

D2D free downloads are rows with a zero transaction/list price and positive net units. KDP free units come from `Orders Processed` and `eBook Orders Placed`, with exact overlapping records deduplicated. KDP paid counts use eBook royalty units and available paperback/hardcover royalty or explicitly formatted print-order units. KENP processing prefers total pages read and listened, then sums read and listened, then falls back to the legacy normalized-page field.

Supported dashboard inputs: D2D CSV and KDP `.xlsx` / `.xls` workbooks. A current or legacy KDP KENP report can be uploaded separately.
