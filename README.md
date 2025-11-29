# Mini-Project-sem-3-
Description-A single-page, interactive dashboard that lets users upload tabular data (CSV) and instantly explore it with visual charts. Designed for demos and presentations, it’s client-first (frontend-only) with optional Flask backend support for server-side processing. Focus: fast insights, easy mapping of columns to axes, and many chart options.
Overview-Upload & Preview: CSV upload (first row = headers). Instant preview of top rows.

Column Mapping: Pick X (feature) and one or more Y (target) columns. Multi-series supported.

Chart Types: Line, Area, Bar, Scatter, Pie, Doughnut, Polar Area, Bubble, Radar, Table.

Aggregation & Filters: Sum/average/count aggregations for categorical charts; simple filter (col/operator/value).

Auto-render Option: Automatically pick sensible X/Y and render after upload.

Correlation: Compute pairwise Pearson correlations for numeric columns (client-side).

Download: Save rendered chart as PNG.

Favorites & Search: Mark cards as favorites, search cards.

Modal Previews & Navigation: Each visualization card opens a modal with preview, related links, and demo “open page”.
