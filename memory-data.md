# Data Reference

## File locations
- Raw exports: `data/week-NN-raw.csv`
- v2 house template: team drive → `Templates/`

## CSV columns
| Column | Notes |
|--------|-------|
| `product` | Product name |
| `units` | Units sold |
| `unit_price` | Price per unit (USD) |
| `total` | Often blank — always recompute as `units × unit_price` |

## Data rules
- Drop rows where `product` is empty before doing any calculations.
- Round all currency values to whole numbers (USD).
