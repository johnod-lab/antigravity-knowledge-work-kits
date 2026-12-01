# Part 1: Sales Command Desk (`01-sales-desk`)

Companion starter kit for **Part 1** of the *Google Antigravity at Work* series: [Google Antigravity for Sales Teams: Account Prep, Deal Reviews, and Pipeline Hygiene](https://medium.com/google-cloud/google-antigravity-for-sales-teams-account-prep-deal-reviews-and-pipeline-hygiene-483a5997a1db) (Medium — Google Cloud).

![Google Antigravity for Sales Teams workflow diagram](assets/hero.png)

## What's Included

- [`GEMINI.md`](GEMINI.md) — Always-on commercial guardrails: blocks invented pricing/discounts/SLAs, enforces buyer quote citations, keeps `accounts-readonly/` immutable, requires CRM/Sheet diff previews, and enforces draft-only external emails.
- [`.agents/skills/account-call-prep/SKILL.md`](.agents/skills/account-call-prep/SKILL.md) — Builds a 1-page pre-call account dossier (`Stakeholder Map`, `Open Commitments & Risks`, and `3 Discovery Questions`) from Calendar, Gmail, Drive, and local notes.
- [`.agents/skills/deal-review-hygiene/SKILL.md`](.agents/skills/deal-review-hygiene/SKILL.md) — Audits 6 core deal pillars (`Green / Amber / Red`), outputs a CRM/Sheet field diff table before writing, and stages a customer recap Gmail draft.
- [`prompts.md`](prompts.md) — 5 copy-paste sales prompts (including a skeptical VP of Sales & Procurement red-team prompt and a QBR skill meta-prompt).
- [`automations.md`](automations.md) — 2 paused `/automation` schedules (`Weekday 7:30 AM` call dossiers, `Friday 2:00 PM` stale-deal radar) + a 48-hour post-proposal `/schedule` timer.

## Quick Setup

1. Copy this folder to `~/sales-desk/` (outside any public Git repository) and open it in [Google Antigravity](https://antigravity.google).
2. Connect **Google Workspace MCP** (Gmail, Calendar, Drive, Docs, and Sheets) and optionally a read-first **Salesforce** or **HubSpot** MCP connector via the Antigravity Plugin Marketplace.
3. Drop call transcripts, RFP PDFs, and mutual close plans for your top 5 active opportunities into `accounts-readonly/`.
4. Run `account-call-prep` manually before tomorrow's customer calls, verify citations, and then configure your paused `/automation` schedules from [`automations.md`](automations.md).
