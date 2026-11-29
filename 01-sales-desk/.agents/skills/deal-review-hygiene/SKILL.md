---
name: deal-review-hygiene
description: >-
  Audits an active sales opportunity against qualification criteria using call
  notes, Gmail threads, and Drive docs, previews proposed CRM or Google Sheet
  updates in a diff table, and stages a draft customer recap. Use before weekly
  forecast calls, deal reviews, or stage progression. Don't use to overwrite CRM
  fields or send follow-up emails automatically.
---

# Deal Review Hygiene & Diff Preview

1. **Audit qualification evidence:** Review `accounts-readonly/<account>/`, recent
   Gmail threads, and the account's Pipeline Sheet row (or read-only CRM record).
2. **Score 6 core deal pillars (`Green / Amber / Red`):**
   - Quantified Business Impact / Metrics
   - Economic Buyer Access
   - Decision Criteria & Technical Validation
   - Paper Process (Legal, Procurement, InfoSec)
   - Verified Champion
   - Mutual Close Plan & Next Dated Step
   Flag missing proof as `Not Verified in Sources`.
3. **Write `briefs/YYYY-MM-DD_<account>-deal-audit.md`:**
   - **Deal Readiness Table** (`Pillar | Rating | Evidence & Source | Action Needed`)
   - **Proposed CRM / Sheet Diff Table** (`Field | Current | Proposed | Source`)
   - **Top 3 Slip Risks** (ranked by impact on target close date)
4. **Stage follow-up safely:** When requested, create a concise **Gmail draft**
   summarizing agreed next steps and owners—never send automatically.
