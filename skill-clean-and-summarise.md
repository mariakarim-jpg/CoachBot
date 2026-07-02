# Skill: Clean & Summarise Dataset

## Name
`clean-and-summarise`

## When to use it
Use this skill every week when the raw sales CSV arrives in `data/`. Run it before building the chart or writing the report. Do not run it on already-cleaned data.

## Steps
1. **Load the file** — open `data/week-NN-raw.csv`.
2. **Drop empty rows** — remove any row where `product` is blank.
3. **Recompute totals** — for every row, set `total = units × unit_price`. Ignore the exported `total` column.
4. **Flag incomplete rows** — if `units` or `unit_price` is blank, note the product name and skip it from totals.
5. **Compute headline total** — sum all valid `total` values.
6. **Find top 3 products** — rank by `total` descending, take the top 3.
7. **Check for outliers** — flag any product whose `total` is more than 3× the average (could be a bulk return or spike).
8. **Write the summary** using the house format:
   - Headline number (total sales)
   - Top 3 products
   - Anything unusual (outliers or skipped rows)
   - One-line takeaway

## Example
**Input:** `data/week-42-raw.csv`

| product | units | unit_price | total |
|---------|-------|------------|-------|
| Notebook | 120 | 2.5 | 300 |
| Pen | 400 | 0.5 | *(blank)* |
| Stapler | *(blank)* | 4.0 | *(blank)* |
| Desk Lamp | 15 | 18.0 | 270 |
| *(empty row)* | | | |
| Marker | 60 | 1.2 | 72 |
| Whiteboard | 3 | 45.0 | *(blank)* |
| Sticky Notes | 250 | 1.0 | 250 |

**After cleaning:**
- Drop empty row
- Recompute: Pen = 200, Whiteboard = 135
- Skip Stapler (units missing) — flag it
- Headline total: 300 + 200 + 270 + 72 + 135 + 250 = **$1,227**
- Top 3: Notebook ($300), Desk Lamp ($270), Sticky Notes ($250)
- Outliers: none above threshold
- Skipped: Stapler (units missing)

**Output summary:**
> Week 42 total sales: **$1,227**. Top products: Notebook, Desk Lamp, Sticky Notes. Stapler skipped (missing units). No major outliers.
