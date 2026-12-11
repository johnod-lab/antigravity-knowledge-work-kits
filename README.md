# Google Antigravity at Work — Knowledge Worker Starter Kits

Open-source starter kits, `GEMINI.md` rules, `SKILL.md` playbooks, on-demand prompts, and draft-only `/automation` templates for the **Google Antigravity at Work** Medium series by John O'Donnell.

Designed for **non-technical knowledge workers** (Sales, Marketing, Finance, Customer Success, Product/Program Ops, Procurement/Legal Ops, HR/Recruiting, and Executive Operations) pairing local folders with **Google Workspace MCP** (Gmail, Calendar, Drive, Docs, and Sheets) and optional Marketplace MCP connectors—zero coding required.

---

## Series Index & Available Kits

| Part | Role / Focus | Starter Folder | Companion Medium Playbook | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Part 0** | **General Knowledge Work (Anchor)** | [`00-general-desk/`](00-general-desk/) | [Using Google Antigravity as a Knowledge Worker Tool: Rules, Skills, Workspace, and Automations](https://medium.com/google-cloud/using-google-antigravity-as-a-knowledge-worker-tool-rules-skills-workspace-and-automations-0a75c428120d) | Published |
| **Part 1** | **Sales & Account Executives** | [`01-sales-desk/`](01-sales-desk/) | [Google Antigravity for Sales Teams: Account Prep, Deal Reviews, and Pipeline Hygiene](https://medium.com/google-cloud/google-antigravity-for-sales-teams-account-prep-deal-reviews-and-pipeline-hygiene-483a5997a1db) | Published |
| **Part 2** | **Marketing & Content Operations** | [`02-marketing-ops/`](02-marketing-ops/) | [Google Antigravity for Marketing Teams: Campaign Briefs, Competitive Tracking, and Brand-Safe Content Ops](https://medium.com/google-cloud/google-antigravity-for-marketing-teams-campaign-briefs-competitive-tracking-and-brand-safe-2b3b352d7f68) | Published |
| **Part 3** | **Finance & FP&A** | [`03-finance-desk/`](03-finance-desk/) | [Google Antigravity for Finance & FP&A: Variance Narratives, Vendor Audits, and Close-Week Readiness](https://medium.com/google-cloud/google-antigravity-for-finance-fp-a-variance-narratives-vendor-audits-and-close-week-readiness-f3f1516db84c) | Published |
| **Part 4** | **Customer Success & AM** | `04-cs-portfolio/` | *QBR Packs, Renewal Risk Radars, and Escalation Briefs* | Planned |
| **Part 5** | **Product & Program Ops (PM/PMO)** | `05-pm-command/` | *Discovery Synthesis, PRD Reviews, and Weekly Executive Status* | Planned |
| **Part 6** | **Procurement & Legal Ops** | `06-legal-procurement/` | *NDA Triage, Vendor Security Questionnaires, and Playbook Diffs* | Planned |
| **Part 7** | **HR, Recruiting & People Ops** | `07-people-ops/` | *Structured Interview Prep, Calibration Briefs, and Onboarding Checklists* | Planned |
| **Part 8** | **Chiefs of Staff & Exec Ops** | `08-exec-ops/` | *Board Prep, Calendar Audits, and Decision Logs* | Planned |
| **Part 9** | **Capstone: Team Rollout & Governance** | `09-enterprise-rollout/` | *Shared Skill Libraries, Enterprise Guardrails, and a 30-Day Pilot Plan* | Planned |
| **Bonus** | **HCLS Operations (Non-Clinical)** | `10-hcls-ops/` | *Zero-PHI Playbooks for Medical Affairs, Market Access, and Health System Ops* | Planned |

---

## Quick Start (5 Minutes)

1. **Copy one role folder** (for example, `00-general-desk/` or `01-sales-desk/`) to a private folder on your machine—do **not** commit real customer files or emails back to a public repo (the included `.gitignore` blocks `inbox/`, `accounts-readonly/`, `briefs/`, and `drafts/` by default).
2. **Open the folder in [Google Antigravity](https://antigravity.google).**
   - Works in either the **Knowledge Work** layout (`Settings > General > Interface Layout`, depending on workspace edition and admin settings) or the standard Antigravity workspace.
3. **Connect Google Workspace MCP** (Gmail, Calendar, Drive, Docs, and Sheets) via your organization's governed Workspace MCP / [Gemini Enterprise](https://antigravity.google/docs/enterprise/) setup or Antigravity Plugin Marketplace.
4. **Review `GEMINI.md` and `.agents/skills/*/SKILL.md`:** Customize materiality thresholds, tone preferences, or folder names before running.
5. **Run interactively first, then automate:** Test a prompt from `prompts.md` manually, inspect every citation and Gmail draft, and only then create and unpause a schedule from `automations.md`.

---

## Safety & Governance Defaults Built Into Every Kit

- **Read-only source folders:** Raw transcripts, PDFs, and exports stay immutable in `inbox/` or `accounts-readonly/`.
- **Exact source citations:** Every metric, quote, and timeline cites its exact email date, Drive Doc title, or local filename (`[Inference]` for judgment calls; explicit `Not verified` placeholders instead of guesses).
- **Diff-first tracker & CRM updates:** Every Google Sheet or CRM workflow previews a `Field | Current | Proposed | Source` table before touching live records.
- **Draft-only background automations:** Scheduled `/automation` routines start **Paused** and restrict unattended runs to local briefs and **Gmail drafts**—never auto-sending external messages.

---

## Disclaimer & Licensing

I am a Customer Engineer at Google Cloud. The opinions, workflows, starter kits, and examples in this repository are my own and do not necessarily represent the official views of Google. All product capabilities referenced in these kits are grounded exclusively in publicly available Google Antigravity, Google Workspace, and Google Cloud documentation ([antigravity.google](https://antigravity.google), [Skills docs](https://antigravity.google/docs/skills), [Rules docs](https://antigravity.google/docs/rules), [Enterprise docs](https://antigravity.google/docs/enterprise/), and the [Google Workspace CLI](https://github.com/googleworkspace/cli)).

- **Rules, Skills, Prompts, and Automation Snippets:** Licensed under the [Apache License 2.0](LICENSE).
- **Prose Guides and Workflow Diagrams (`assets/*.png`):** Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
