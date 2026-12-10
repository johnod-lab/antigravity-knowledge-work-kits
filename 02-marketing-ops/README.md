# Part 2: Marketing & Content Operations Workbench (`02-marketing-ops`)

Companion starter kit for **Part 2** of the *Google Antigravity at Work* series: [Google Antigravity for Marketing Teams: Campaign Briefs, Competitive Tracking, and Brand-Safe Content Ops](https://medium.com/google-cloud/google-antigravity-for-marketing-teams-campaign-briefs-competitive-tracking-and-brand-safe-2b3b352d7f68) (Medium — Google Cloud).

![Google Antigravity for Marketing Teams workflow diagram](assets/hero.png)

## What's Included

- [`GEMINI.md`](GEMINI.md) — Always-on brand, proof & visual guardrails: enforces `brand-kit-readonly/voice-and-claims.md`, requires Claim-Evidence citations (`[Needs Proof]` for unverified claims), protects official logos & ad creatives, blocks unauthorized customer names or pre-GA details, requires Sheet diff previews, and enforces draft-only publishing.
- [`brand-kit-readonly/voice-and-claims.template.md`](brand-kit-readonly/voice-and-claims.template.md) — Ready-to-customize brand voice, banned buzzwords, approved proof-point table, and visual palette / ad-size specs (`1:1`, `4:5`, `16:9`, `9:16`). Drop official SVG logos in `brand-kit-readonly/logos/`.
- [`.agents/skills/launch-brief-to-channel-kit/SKILL.md`](.agents/skills/launch-brief-to-channel-kit/SKILL.md) — Turns one approved Drive Messaging Doc into a coordinated launch kit (`Landing Page Hero & Subheads`, `Email Nurture Sequence`, `3 LinkedIn Angles`, `Customer FAQ`) backed by a shared Proof Point Table.
- [`.agents/skills/competitor-release-monitor/SKILL.md`](.agents/skills/competitor-release-monitor/SKILL.md) — Compares new competitor announcements in `research-inbox/` against your Positioning Matrix Google Sheet and flags claims requiring PMM validation.
- [`.agents/skills/ad-creative-brief-and-variants/SKILL.md`](.agents/skills/ad-creative-brief-and-variants/SKILL.md) — Generates clean, text-free campaign visual concepts, composites official vector logos and proof-checked headlines across `1:1`, `4:5`, `16:9`, and `9:16` ad sizes, and builds an HTML Brand/Legal review contact sheet. See illustrative example output in [`assets/skill3-ad-example.png`](assets/skill3-ad-example.png).
- [`prompts.md`](prompts.md) — 6 copy-paste marketing prompts (including multi-format brand-safe ad image generation, Website Copy Tracker diff preview, skeptical Buyer & Brand/Legal red-team review, and a webinar repurposing skill meta-prompt).
- [`automations.md`](automations.md) — 2 paused `/automation` schedules (`Monday 8:00 AM` market & competitor signal digest, `Thursday 3:00 PM` launch-readiness audit) + a 24-hour post-launch `/schedule` metrics readout timer.

## Quick Setup

1. Copy this folder to `~/marketing-ops/` (outside any public Git repository) and open it in [Google Antigravity](https://antigravity.google).
2. Connect **Google Workspace MCP** (Docs, Sheets, Slides, Drive, and Gmail) and optionally **Notion**, **Figma**, or **Slack** via the Antigravity Plugin Marketplace.
3. Copy `brand-kit-readonly/voice-and-claims.template.md` to `brand-kit-readonly/voice-and-claims.md` and populate your real voice rules, banned phrases, and approved proof links.
4. Run `launch-brief-to-channel-kit` interactively on one upcoming launch Messaging Doc, check every `[Needs Proof]` flag, and then configure your paused `/automation` schedules from [`automations.md`](automations.md).
