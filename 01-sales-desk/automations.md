# Scheduled Automations & Timers — Sales Command Desk (Part 1)

> **Safety reminder:** New automations in Google Antigravity start **Paused**. Run each workflow once interactively, check every citation and Gmail draft, and only then unpause in the **Automations** tab. Adjust `America/New_York` and `~/sales-desk/` to match your local setup.

## 1. Weekday 7:30 AM — Today's Customer Call Dossiers
```text
/automation every weekday at 7:30 AM America/New_York
In ~/sales-desk/, check today's accepted Google Calendar events with external
attendees. For each external customer meeting, run account-call-prep using
30-day Gmail threads, matching Drive files, and accounts-readonly/. Save each
dossier to briefs/YYYY-MM-DD_<account>-prep.md and write a 10-line morning
index in briefs/YYYY-MM-DD_call-index.md. Never send emails or edit CRM/Sheets.
```

## 2. Friday 2:00 PM — Stale Deal & Unanswered Follow-Up Radar
```text
/automation every Friday at 2:00 PM America/New_York
In ~/sales-desk/, cross-check active opportunities in the Google Sheet
"Pipeline Tracker" against Sent and Inbox Gmail threads from the last 10 days.
List every active deal with no customer reply for >5 business days or a close
date within 30 days lacking a scheduled next meeting in
briefs/YYYY-MM-DD_stale-deal-radar.md. Stage short, helpful 3-sentence check-in
Gmail drafts for the top 5 accounts (never auto-send).
```

## One-Off Live Follow-Up Timer (`/schedule`)
```text
/schedule in 48 hours, check the "Enterprise Proposal & Mutual Close Plan" Gmail
thread; if the buyer has not replied yet, draft a concise 3-sentence follow-up
in Gmail offering to walk through commercial or security questions—do not send.
```
