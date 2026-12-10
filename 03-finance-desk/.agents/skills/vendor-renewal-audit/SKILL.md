---
name: vendor-renewal-audit
description: >-
  Cross-references executed vendor contract PDFs in contracts-readonly/ against
  Gmail renewal notices and the Vendor Spend Tracker Google Sheet to surface
  opt-out deadlines within 60 days, uplift caps, and seat-utilization questions.
  Use for weekly vendor governance, procurement prep, or quarterly budget reviews.
  Don't use to email vendors, approve renewals, or overwrite the Spend Sheet.
---

# Vendor Renewal & Spend Audit

1. **Cross-check contract and spend sources:** Read executed PDFs in
   `contracts-readonly/`, the "Vendor Spend Tracker" Google Sheet, and Gmail threads
   containing renewal notices or vendor quotes from the last 60 days.
2. **Extract exact commercial clauses:** For each contract renewing within 90 days,
   capture renewal date, auto-renewal opt-out notice window (days), contractual
   uplift cap (%), annual commitment, and named internal owner. Mark absent terms
   `Not Verified in Sources — Check Executed PDF`.
3. **Flag immediate action tiers:**
   - **Red (`<= 30 days` to opt-out notice deadline)**
   - **Amber (`31–60 days` to opt-out notice deadline)**
   - **Watch (`61–90 days` or unverified uplift cap)**
4. **Write `close-packs/YYYY-MM-DD_renewal-radar.md`:**
   - **Priority Opt-Out Table** (`Vendor | Tier | Opt-Out Deadline | Annual Spend |
     Uplift Cap | Owner | Exact PDF Page / Sheet Row`)
   - **Unused-Seat & Renegotiation Questions** (concrete owner prompts grounded in
     contract clauses and spend trends)
   - **Proposed Spend Sheet Diffs** (read-only preview for any stale renewal dates)
