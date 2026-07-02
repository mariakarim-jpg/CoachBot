# Session Notes — saved before fresh session

## Key decisions
- Report format is one page: headline total → top 3 products → outliers → one-line takeaway.
- We moved the report to **Monday** so it's ready for the Monday leadership call.
- We use the **v2 template** (switched after March mix-up; v2 adds a week-over-week change line at the top).
- Raw data arrives every **Tuesday** morning in `data/week-NN-raw.csv`.
- Pipeline access is self-serve — Sarah left in March.

## Data rules
- Always drop empty rows before computing totals.
- Never trust the export's `total` column — recompute as `units × unit_price`.
- Columns: `product`, `units`, `unit_price`, `total`.
- v2 template lives in the team drive under `Templates/`.

## Lessons learned
- **March:** blank rows caused wrong totals — drop them first, every time.
- **April:** missed a bulk return outlier — always eyeball the top 3 before sending.
- **Past:** emailed last week's chart by mistake — always rebuild the chart from this week's file.

## Current task status
- [x] Migrate team notes into repo
- [ ] Set up Monday-morning reminder
- [ ] Write week 42 summary
- [ ] Double-check April outlier rule still catches big returns
- [ ] Ask design for new chart colours
