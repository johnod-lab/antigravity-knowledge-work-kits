# On-Demand Prompts — Finance & FP&A Command Desk (Part 3)

## 1. Monthly Flux Commentary Draft (`Sheets + CSV + Gmail`)
```text
Run monthly-variance-narrative for November close using exports-readonly/nov-actuals.csv,
the Google Sheet "FY26 Operating Budget vs. Actuals" (tab "OpEx Summary"), and Gmail
threads labeled "Close-Explanations" from the last 10 days. Reconcile line items to the
headline total first, flag anything above +/- 5% or $25,000, separate timing from
run-rate changes, and save close-packs/2026-11_variance-narrative.md with exact citations.
```

## 2. Vendor Auto-Renewal & Uplift Audit (`PDFs + Gmail + Spend Sheet`)
```text
Run vendor-renewal-audit across all PDFs in contracts-readonly/, Gmail renewal notices
from the past 60 days, and the Google Sheet "Vendor Spend Tracker". Highlight every
contract hitting its 60- or 30-day opt-out deadline, cite the exact PDF page for each
uplift cap, and list concrete seat-utilization questions for department owners in
close-packs/renewal-audit-draft.md.
```

## 3. Close Tracker Diff Preview (`Read First, Confirm Before Writing`)
```text
Read department accrual confirmation emails received in Gmail this week and compare them
against the Google Sheet "Monthly Close Tracker" (tab "Accruals"). Do NOT edit the Sheet.
Output a diff table (`Department | Row/Cell | Current Status | Proposed Amount & Status |
Email Subject & Timestamp`) in drafts/close-tracker-diff.md for my approval.
```

## 4. Red-Team Executive Review (`Skeptical CFO & External Auditor`)
```text
Audit close-packs/2026-11_variance-narrative.md and our draft Google Doc "Monthly Board
Financial Summary" as a skeptical CFO and External Auditor. List the 8 assumptions or
statements most vulnerable to follow-up questioning, rate each Red / Amber / Green, and
name the exact Sheet cell, CSV row, or supporting document required to prove it.
```

## 5. Meta-Prompt: Package a Recurring Close Workflow Into a Skill
```text
Package the exact cash-bridge checks, materiality thresholds, reconciliation assertions,
and citation table format we just used into .agents/skills/monthly-cash-bridge/SKILL.md,
with explicit Use and Don't use boundaries in the YAML frontmatter.
```
