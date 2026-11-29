# On-Demand Prompts — General Knowledge Worker Desk (Part 0)

## 1. Morning Meeting Prep (`Calendar + Gmail + Drive`)
```text
Check my Google Calendar for today's meetings (skip declined invites). Search
recent Gmail threads with those participants and pull related Drive Docs or
Slides. Write a 1-page prep brief in briefs/today-prep.md with each meeting's
goal, open questions, and the top 2 things to read beforehand.
```

## 2. Gmail Inbox Triage & Draft Replies (`Never Auto-Send`)
```text
Search unread and flagged Gmail threads from the last 48 hours waiting on a
reply from me. Rank them by urgency in a table, summarize each ask in one line,
and save concise draft replies as Gmail drafts (do NOT send).
```

## 3. Cross-Source Synthesis (`Local PDFs + Drive Docs`)
```text
Read every PDF in inbox/q4-research/ alongside the Google Doc "Q4 Strategy" in
Drive. Save briefs/q4-landscape.md showing: (1) where sources agree,
(2) side-by-side contradictions with exact filenames/sections, and (3) top 3
unsubstantiated claims.
```

## 4. Google Sheet Diff Preview (`Read First, Confirm Before Writing`)
```text
Compare action items from our last workshop Gmail thread and inbox/call-notes.md
against the Google Sheet "Program Milestone Tracker". Do not edit the Sheet yet.
Show a diff table (`Row Key | Column | Current | Proposed | Source`) for my approval.
```

## 5. Red-Team Executive Risk Review
```text
Review our draft Google Doc "Cloud Migration Business Case" (or
briefs/proposal-draft.md) as a skeptical CFO and security lead. List the 8
weakest claims ranked Red / Amber / Green, the toughest executive question per
row, and which Doc, Sheet, or file provides the answer.
```

## 6. Meta-Prompt: Package Today's Session Into a Skill
```text
Package the exact steps, Workspace lookups, draft-only guardrails, and output
template we just used into .agents/skills/<name>/SKILL.md, with explicit
trigger and non-trigger criteria in the YAML description.
```
