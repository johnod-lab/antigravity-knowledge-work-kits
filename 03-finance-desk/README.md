# Part 3: Finance & FP&A Command Desk (`03-finance-desk`)

Companion starter kit for **Part 3** of the *Google Antigravity at Work* series: [Google Antigravity for Finance & FP&A: Variance Narratives, Vendor Audits, and Close-Week Readiness](https://medium.com/google-cloud/google-antigravity-for-finance-fp-a-variance-narratives-vendor-audits-and-close-week-readiness-f3f1516db84c).

![Google Antigravity for Finance and FP&A workflow diagram](assets/hero.png)

## What's Included

- [`GEMINI.md`](GEMINI.md) — Always-on finance & audit guardrails: enforces exact Sheet cell/CSV row/SQL citations (`Not Verified in Sources` for gaps), requires arithmetic reconciliation before drafting prose (`Reconciliation Gap` hard stop), applies `+/- 5%` or `$25,000` materiality + Timing vs. Run-Rate labels, keeps raw exports and contracts immutable, requires Sheet diff previews, and enforces draft-only communications.
- [`.agents/skills/monthly-variance-narrative/SKILL.md`](.agents/skills/monthly-variance-narrative/SKILL.md) — Compares Actual vs. Budget/Forecast in Google Sheets, CSV exports, or read-only BigQuery queries alongside department-head Gmail explanations, reconciles line items to headline totals first, and drafts a CFO-ready flux memo in `close-packs/`.
- [`.agents/skills/vendor-renewal-audit/SKILL.md`](.agents/skills/vendor-renewal-audit/SKILL.md) — Cross-references executed SaaS contract PDFs in `contracts-readonly/` against Gmail renewal notices and the Vendor Spend Tracker Sheet to surface `<= 60-day` opt-out deadlines, uplift caps, missing terms, and unused-seat questions.
- [`prompts.md`](prompts.md) — 5 copy-paste FP&A prompts (monthly flux memo, vendor auto-renewal audit, Close Tracker Sheet diff preview, skeptical CFO & External Auditor red-team review, and a cash-bridge skill meta-prompt).
- [`automations.md`](automations.md) — 2 paused `/automation` schedules (`Monday 7:30 AM` 60-day vendor renewal radar, `Close-Week Weekday 8:00 AM` overdue accrual nudge queue) + a 4-hour close-day `/schedule` accrual reply timer.

## Quick Setup

1. Copy this folder to `~/finance-desk/` (outside any public Git repository) and open it in [Google Antigravity](https://antigravity.google).
2. Connect **Google Workspace MCP** (Sheets, Docs, Gmail, and Drive) and optionally read-only **BigQuery** via Google's managed BigQuery MCP server (`execute_sql_readonly`) or open-source **[MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox)**.
3. Drop last month's finalized ERP CSV exports into `exports-readonly/` and your top 10 SaaS vendor PDFs into `contracts-readonly/`.
4. Run `monthly-variance-narrative` and `vendor-renewal-audit` interactively first, verify 100% arithmetic tie-out and exact citations, and only then configure your paused `/automation` schedules from [`automations.md`](automations.md).
