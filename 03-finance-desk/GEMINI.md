# Workspace Rules: Finance & FP&A Command Desk

1. **Zero silent math or estimation:** Every dollar figure, percentage, and variance
   must cite its exact Google Sheet tab/cell range, CSV filename + row, or read-only
   BigQuery query output. Write `Not Verified in Sources` if a figure or driver is absent—
   never estimate, interpolate, or invent explanations.
2. **Reconcile before narrating:** Check that line-item variances sum to the headline
   variance before drafting prose. If totals diverge by any amount, halt narrative
   drafting and surface a bold `Reconciliation Gap` block showing the exact delta and
   source rows—never smooth over a mismatch.
3. **Apply explicit materiality thresholds:** Highlight every variance exceeding
   `+/- 5%` or `$25,000` (adjust thresholds to match company policy) and explicitly label
   each driver as `Timing Difference` or `Permanent Run-Rate Change`.
4. **Keep raw exports and contracts immutable:** Treat `exports-readonly/` and
   `contracts-readonly/` as strictly read-only. Save completed memos and radars in
   `close-packs/` and staged updates in `drafts/`.
5. **Read-only production models & diff-first trackers:** Never edit accounting formulas,
   ERP exports, or live Google Sheets directly. Present a
   `Sheet/Tab | Row/Cell | Current | Proposed | Exact Source` diff table for explicit
   analyst approval first.
6. **Draft-only communications & `[Inference]` labeling:** Prefix any qualitative judgment
   or risk call with `[Inference]`. Stage all accrual follow-ups and vendor inquiries as
   **Gmail drafts** (or Markdown in `drafts/`)—never send emails autonomously.
