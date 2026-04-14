# Retail Sales & Conversion Analytics

> An end-to-end analytics case study: store-level sales performance, conversion-rate diagnostics, and category profitability across a multi-billion-dollar retailer.

**Status:** Active case study · **Stack:** SQL (T-SQL / BigQuery) · Python · Power BI · dbt · Git

---

## The business question

Retail leaders were seeing category revenue swings they could not explain from headline numbers alone. A single category carrying **$10M+ in annual revenue** was down 6% WoW, but the executive summary only showed a flat trend. Where was the leak — traffic, conversion, basket, or mix?

This repo walks through how I'd decompose that question, build the data model, and ship a leadership-ready answer in under a week.

## What's inside

| Folder | What it contains |
|---|---|
| `/sql` | Warehouse queries: daily store-day facts, conversion funnel, category contribution, cohorted returns |
| `/notebooks` | Python exploration — outlier detection, weather/holiday effects, promo lift |
| `/powerbi` | PBIX file + screenshots of the exec-facing dashboard |
| `/docs` | BRD, data dictionary, measurement plan, stakeholder sign-off template |
| `/tests` | dbt-style row count, uniqueness, and referential checks |

## Analytical approach

1. **Decompose the KPI.** Revenue = Traffic × Conversion × AOV × Mix. Each lever gets its own fact and its own owner.
2. **Isolate the driver.** Hold three levers constant, compare the fourth WoW / YoY, store-by-store.
3. **Pressure-test the story.** Re-run on a holdout of 4 stores before the leadership readout.
4. **Ship the ask.** A single slide: *"Here is the $X leak, here is who owns it, here is what changes next week."*

## Example insight (anonymized)

> Category A was down 6% WoW at the network level. Decomposition showed traffic was **flat**, AOV was **up 2%**, but conversion on Fridays dropped from 18% to 13% — isolated to 7 stores that had recently changed their weekend staffing model. Fix: roll back the staffing change in those 7 stores. Estimated recoverable revenue: **~$480K / quarter**.

## Why this matters for a BA / BI role

- **Business framing first, SQL second.** The code is only useful if the question is sharp.
- **Reproducible.** Every number in the dashboard traces back to a query in `/sql` and a test in `/tests`.
- **Stakeholder-ready.** `/docs` shows what I hand a VP, not just what I hand an engineer.

## Related work

- [`bi-dashboard-portfolio`](https://github.com/kiran-shahi/bi-dashboard-portfolio) — Power BI / Tableau / Qlik dashboards
- [`sql-analytics-playbook`](https://github.com/kiran-shahi/sql-analytics-playbook) — reusable SQL patterns for analysts
- [`product-analytics-experiments`](https://github.com/kiran-shahi/product-analytics-experiments) — A/B test design & readouts
- [`ba-documentation-templates`](https://github.com/kiran-shahi/ba-documentation-templates) — BRDs, FRDs, user stories

## About

Built by **Kiran Shahi** — Senior Business Analyst, 8+ years across retail, fintech, and enterprise analytics. Currently at The Brick (Vancouver, Canada).

Open to Senior BA, BI Developer, and Analytics Lead roles. [LinkedIn →](https://www.linkedin.com/in/kiran-shahi-385297104/)
