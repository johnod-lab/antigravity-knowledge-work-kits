# Scheduled Automations & Timers — General Knowledge Worker Desk (Part 0)

> **Safety reminder:** New automations in Google Antigravity start **Paused**. Test each workflow interactively once, inspect every citation and Gmail draft, and only then toggle the schedule active. Adjust `America/New_York` and `~/work-command-desk/` to match your local setup.

## 1. Weekday 7:30 AM Morning Briefing & Draft Queue
```text
/automation every weekday at 7:30 AM America/New_York
In ~/work-command-desk/, run the workspace-daily-brief skill for today's date:
scan accepted Google Calendar meetings, unread/urgent Gmail threads from the
last 24 hours, and linked Drive Docs. Write briefs/YYYY-MM-DD_daily-brief.md
and save suggested replies as Gmail drafts (never send automatically).
```

## 2. Monday 8:00 AM Weekly Research Digest
```text
/automation every Monday at 8:00 AM America/New_York
In ~/work-command-desk/, check new PDFs or notes added to inbox/weekly-reading/
over the past 7 days plus newsletters labeled "Industry-Digest" in Gmail. Use
exec-brief-builder to write a 400-word synthesis in briefs/ comparing new trends
against last Monday's brief without repeating prior topics.
```

## 3. Friday 3:00 PM Open-Loops & Accountability Audit
```text
/automation every Friday at 3:00 PM America/New_York
Audit briefs/decision-log.md and Sent/Inbox Gmail threads from the last 5 days
where an open deliverable has gone unanswered >72 hours. Write
briefs/YYYY-MM-DD_weekly-open-loops.md summarizing overdue items and stage polite
follow-up nudges in drafts/ for Monday review.
```

## One-Off Live Follow-Up Timer (`/schedule`)
```text
/schedule in 3 hours, re-check the "Q4 Vendor RFP" Gmail thread; if the partner
replied with revised pricing, update briefs/vendor-comparison.md and flag deltas
in drafts/followup.md.
```
