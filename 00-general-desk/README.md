# Part 0: General Knowledge Worker Command Desk (`00-general-desk`)

Companion starter kit for [Using Google Antigravity as a Knowledge Worker Tool: Rules, Skills, Workspace, and Automations](https://medium.com/google-cloud/using-google-antigravity-as-a-knowledge-worker-tool-rules-skills-workspace-and-automations-0a75c428120d) (Medium — Google Cloud).

![Google Antigravity for Knowledge Work workflow diagram](assets/hero.png)

## What's Included

- [`GEMINI.md`](GEMINI.md) — Always-on citation discipline, immutable `inbox/`, and draft-only Google Workspace guardrails.
- [`.agents/skills/workspace-daily-brief/SKILL.md`](.agents/skills/workspace-daily-brief/SKILL.md) — Morning Calendar + Gmail + Drive prep brief & safe Gmail draft staging.
- [`.agents/skills/exec-brief-builder/SKILL.md`](.agents/skills/exec-brief-builder/SKILL.md) — Multi-source synthesis across local PDFs and shared Google Docs/Sheets.
- [`prompts.md`](prompts.md) — 6 copy-paste on-demand prompts (including Sheet diff previews, CFO red-team review, and the skill-packaging meta-prompt).
- [`automations.md`](automations.md) — 3 paused `/automation` schedules (`7:30 AM` morning prep, Monday research digest, Friday open-loops audit) + a `/schedule` timer.

## Quick Setup

1. Copy this folder to `~/work-command-desk/` (or open it directly in Google Antigravity).
2. Connect Google Workspace MCP (Gmail, Calendar, Drive, Docs, and Sheets).
3. Drop reference PDFs or notes into `inbox/` (kept read-only) and run a prompt from [`prompts.md`](prompts.md).
4. Test each schedule manually before unpausing in Antigravity's **Automations** tab.
