# On-Demand Prompts — Sales Command Desk (Part 1)

## 1. 60-Second Pre-Call Account Briefing (`Calendar + Gmail + Drive`)
```text
Run account-call-prep for my 2:00 PM customer call today. Pull 30-day Gmail
threads with those external attendees, linked Drive decks, and any files in
accounts-readonly/. Save briefs/today-2pm-prep.md with open commitments,
stakeholder priorities, and 3 pointed discovery questions.
```

## 2. Call Transcript to Customer Recap Draft (`Never Auto-Send`)
```text
Read accounts-readonly/northwind-discovery-call.md and extract: (1) confirmed
business pain points with quotes, (2) agreed next steps with owners and dates,
and (3) open technical or commercial questions. Save a concise customer recap
as a Gmail draft (do NOT send) and list any unverified pricing questions
separately in drafts/internal-checks.md.
```

## 3. Pipeline Sheet / CRM Diff Preview (`Read First, Confirm Before Writing`)
```text
Compare this week's call notes in accounts-readonly/ and Sent/Inbox Gmail
threads against my Google Sheet "Q4 Pipeline Tracker" (or read-only CRM fields).
Do NOT edit the Sheet or CRM. Output a diff table
(`Account | Field | Current | Proposed | Exact Source`) for my review.
```

## 4. Red-Team Deal Review (`Skeptical VP of Sales & Procurement Lead`)
```text
Run deal-review-hygiene on our active opportunity using
accounts-readonly/enterprise-deal/ and the Drive Doc "Mutual Close Plan".
Then red-team it as a skeptical VP of Sales and Procurement Lead: list the 6
weakest assumptions that could push this deal into next quarter and the exact
question I must ask on the next call.
```

## 5. Meta-Prompt: Package Your QBR or Renewal Prep Into a Skill
```text
Package the exact steps, Workspace lookups, commercial guardrails, and output
table we just used for this quarterly account review into
.agents/skills/qbr-account-prep/SKILL.md, with clear Use and Don't use triggers
in the YAML frontmatter.
```
