---
name: competitor-release-monitor
description: >-
  Compares newly dropped competitor release notes, blog posts, or PDFs in
  research-inbox/ against the team's Positioning Matrix Google Sheet, outputting
  a side-by-side delta table with verified counterpoints and PMM validation flags.
  Use when tracking competitor launches or preparing weekly market signal briefs.
  Don't use to edit the live Positioning Matrix Sheet or publish external
  competitive claims without PMM sign-off.
---

# Competitor Release Monitor & Positioning Diff

1. **Collect new competitive inputs (read-only):**
   - Scan `research-inbox/` for newly added PDFs, press releases, release notes, or analyst
     clips (plus optional Gmail newsletters labeled `Market-Signals` within the lookback window).
   - Read the current Positioning Matrix Google Sheet (and `brand-kit-readonly/voice-and-claims.md`).
2. **Separate public facts from positioning claims:**
   - Quote or summarize each competitor announcement with exact filename/URL and publish date.
   - Match each announcement against existing rows in the Positioning Matrix Sheet.
3. **Write `campaigns/YYYY-MM-DD_competitor-diff.md`:**
   - **Executive Delta Summary (3 bullets):** What actually changed vs. marketing repackaging.
   - **Side-by-Side Comparison Table:**
     `Area | Competitor Claim & Date | Our Verified Counterpoint | Source | Status`
   - Mark counterpoints backed by public docs as `Verified`; mark gaps or unverified claims
     as `[Needs PMM Verification]`.
4. **Preview Positioning Matrix updates (read-only):**
   - Append a `Row | Column | Current | Proposed | Source` table showing suggested updates to
     the Positioning Matrix Sheet—never edit the Sheet until approved.
