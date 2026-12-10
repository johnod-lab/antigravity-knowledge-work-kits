---
name: monthly-variance-narrative
description: >-
  Compares Actual vs. Budget or Forecast from Google Sheets, CSV exports in
  exports-readonly/, or read-only BigQuery queries, incorporates department-head
  Gmail explanations, verifies arithmetic reconciliation, and drafts a CFO-ready
  flux memo in close-packs/. Use during monthly or quarterly close variance
  reviews. Don't use to edit live Sheets, modify formulas, or estimate missing
  accounting numbers.
---

# Monthly Variance Narrative

1. **Inventory sources (read-only):** Identify the target Google Sheet tabs, CSV
   exports in `exports-readonly/`, optional read-only BigQuery rollups
   (`execute_sql_readonly`), and department-head Gmail threads for the close period.
2. **Run arithmetic reconciliation first:** Verify that department/line-item Actuals,
   Budgets, and dollar variances tie to the headline totals. If any mismatch appears,
   stop and print a `Reconciliation Gap` table with exact cell/row references before
   continuing.
3. **Filter by materiality (`+/- 5%` or `$25,000`):** Flag every material line item,
   link the exact email subject/date explaining the variance (or mark `Driver Missing —
   Follow Up With Owner`), and tag each driver `Timing Difference` or
   `Permanent Run-Rate Change`.
4. **Write `close-packs/YYYY-MM_variance-narrative.md`:**
   - **Executive Summary** (3 BLUF bullets: headline variance, top 2 favorable/unfavorable
     drivers, and net run-rate impact)
   - **Reconciliation Check** (`Pass` with total tie-out, or `Reconciliation Gap` alert)
   - **Material Flux Table** (`Line Item | Budget | Actual | Delta $ / % | Timing vs.
     Run-Rate | Driver & Exact Source`)
   - **Open Follow-Ups** (missing department explanations ready for Gmail draft nudges)
