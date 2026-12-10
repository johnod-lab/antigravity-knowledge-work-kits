# Scheduled Automations & Timers — Finance & FP&A Command Desk (Part 3)

> **Safety reminder:** New automations in Google Antigravity start **Paused**. Run each workflow once interactively, verify every cell citation and Gmail draft, and only then unpause in the **Automations** tab. Adjust `America/New_York` and `~/finance-desk/` to match your local setup.

## 1. Monday 7:30 AM — 60-Day Vendor Renewal & Opt-Out Radar
```text
/automation every Monday at 7:30 AM America/New_York
In ~/finance-desk/, run vendor-renewal-audit across contracts-readonly/, the Google Sheet
"Vendor Spend Tracker", and Gmail renewal notices from the last 14 days. Flag every
contract within 60 or 30 days of its auto-renewal opt-out deadline in
close-packs/YYYY-MM-DD_renewal-radar.md with exact PDF page and Sheet row citations.
Never send emails or edit the Spend Tracker Sheet.
```

## 2. Close-Week Weekday 8:00 AM — Overdue Accrual & Close-Checklist Nudge Queue
```text
/automation every weekday at 8:00 AM America/New_York
In ~/finance-desk/, audit the Google Sheet "Monthly Close Checklist" against Gmail
threads from the last 5 days for any department accrual or variance explanation past its
target due date. Write close-packs/YYYY-MM-DD_close-readiness.md listing open owners and
blockers, and stage short, polite reminder Gmail drafts for overdue leads (never
auto-send; pause this automation once monthly close locks).
```

## One-Off Live Close-Day Timer (`/schedule`)
```text
/schedule in 4 hours, check Gmail for Engineering and Marketing accrual replies; update
close-packs/accrual-status.md with received dollar amounts, exact email timestamps, and
who is still outstanding—do not edit the Close Tracker Sheet or send follow-ups.
```
