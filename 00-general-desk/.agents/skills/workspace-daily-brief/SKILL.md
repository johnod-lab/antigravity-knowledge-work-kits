---
name: workspace-daily-brief
description: >-
  Prepares a daily briefing using Google Calendar, Gmail, and Google Drive files,
  and stages Gmail draft replies without sending. Use when asked to prep for
  today's meetings, triage emails, or summarize upcoming calendar threads.
  Don't use to send emails or modify calendar invites automatically.
---

# Workspace Daily Prep & Inbox Brief

1. **Pull today's schedule:** List accepted and tentative Google Calendar events for the target date, excluding declined invites.
2. **Gather email and file context:** For each meeting or priority thread:
   - Search relevant Gmail threads from the last 14 days for open questions or asks.
   - Locate linked or matching Google Docs, Slides, and Sheets in Drive (read-only).
3. **Write `briefs/YYYY-MM-DD_daily-brief.md`:**
   - **Top 3 Priorities** (what needs a decision today)
   - **Meeting Prep** (`Time | Meeting | Related Email/Drive Links | Prep Note`)
   - **Inbox Items Needing a Reply** (one-line summary + suggested response)
4. **Stage drafts safely:** When requested, create **Gmail drafts** (never send) or save copy in `drafts/`.
