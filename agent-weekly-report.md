# Agent: Weekly Report Pack

## What it is
An agent that runs the full weekly pipeline end-to-end: it cleans the data, builds the chart description, writes the report, and drafts the email — making judgment calls at each step.

## When to use it
Run this agent every Monday morning with the latest `data/week-NN-raw.csv` file. It replaces doing the three weekly tasks manually.

## What it does (decision loop)

### Step 1 — Clean & summarise
- Runs the `clean-and-summarise` skill on the current week's CSV.
- **Decision:** if more than 2 rows are missing data, it stops and asks for confirmation before continuing.

### Step 2 — Build chart description
- Takes the cleaned top-3 products and headline total.
- Produces a bar chart specification: product names on X axis, total sales on Y axis, values labelled.
- **Decision:** if any product's total is more than 3× the average, it adds an outlier callout annotation to the chart.

### Step 3 — Write the report
- Fills the v2 template:
  - Week-over-week change line (requires last week's total — ask if not available)
  - Headline total
  - Top 3 products
  - Outliers section (if any)
  - One-line takeaway
- **Decision:** if the headline total dropped more than 20% from last week, it flags this prominently and adjusts the takeaway tone.

### Step 4 — Draft the email
- Subject: `Weekly Sales Summary — Week NN`
- Body: paste the one-page report
- Recipients: the team
- **Decision:** if there are flagged outliers or a large drop, it adds a note at the top of the email: "Heads up — see outliers section."
- **Does not send** — it drafts the email and waits for human approval before sending.

## Inputs
- `data/week-NN-raw.csv` — this week's raw export
- Last week's headline total (optional — agent will ask if missing)

## Outputs
- Cleaned dataset summary
- Chart specification
- Completed v2 report (one page)
- Draft email ready for review

## Example run
```
> Run agent-weekly-report for week 42

[Step 1] Cleaning data/week-42-raw.csv...
  - Dropped 1 empty row
  - Recomputed totals for Pen, Whiteboard
  - Skipped Stapler (missing units) — flagged
  - Headline total: $1,227

[Step 2] Building chart...
  - Top 3: Notebook $300, Desk Lamp $270, Sticky Notes $250
  - No outliers above threshold

[Step 3] Writing report...
  - No last-week total provided — week-over-week line skipped
  - Report complete (1 page)

[Step 4] Drafting email...
  - Subject: Weekly Sales Summary — Week 42
  - Note added: "Stapler excluded from totals (missing units data)"

Ready for review. Send? [y/n]
```
