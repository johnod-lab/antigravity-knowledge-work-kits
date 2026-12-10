# Scheduled Automations & Timers — Marketing & Content Ops Workbench (Part 2)

> **Safety reminder:** New automations in Google Antigravity start **Paused**. Run each workflow once interactively, check every citation, `[Needs Proof]` tag, and Gmail draft, and only then unpause in the **Automations** tab. Adjust `America/New_York` and `~/marketing-ops/` to match your local setup.

## 1. Monday 8:00 AM — Weekly Market & Competitor Signal Digest
```text
/automation every Monday at 8:00 AM America/New_York
In ~/marketing-ops/, scan files added to research-inbox/ and Gmail newsletters
labeled "Market-Signals" from the past 7 days. Cross-check against the last two
digests in campaigns/ so prior topics are never repeated, run
competitor-release-monitor against our Google Sheet "Product Positioning Matrix",
and write a 1-page brief to campaigns/YYYY-MM-DD_market-signals.md. Never edit
the Sheet or send external emails.
```

## 2. Thursday 3:00 PM — Next-Week Launch Readiness & Asset Audit
```text
/automation every Thursday at 3:00 PM America/New_York
In ~/marketing-ops/, read the Google Sheet "Campaign Launch Calendar" and the
matching Drive campaign folders for items launching in the next 10 days. List
missing creative assets, copy still containing [Needs Proof] tags, or unapproved
sign-offs in campaigns/YYYY-MM-DD_launch-readiness.md. Stage polite 3-sentence
internal Gmail draft nudges for each overdue owner (never auto-send).
```

## One-Off Live Follow-Up Timer (`/schedule`)
```text
/schedule in 24 hours, read the Google Sheet "Campaign Results Tracker" for today's
launch email open rate, click-through rate, and reply volume, and write a concise
5-bullet Day-1 readout in campaigns/launch-day1-readout.md flagging any metric
missing from the Sheet.
```
