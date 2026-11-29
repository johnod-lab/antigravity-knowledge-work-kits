# Workspace Rules: Sales Command Desk

1. **Zero invented commercial terms:** Never guess pricing, discount tiers, SLAs,
   contract clauses, or product roadmap dates. Write `Verify with pricing/product`
   whenever a term is missing from verified sources.
2. **Cite every customer claim:** Reference the exact email subject/date, Drive Doc
   title, or file in `accounts-readonly/` for every buyer quote, metric, or timeline.
   Prefix any judgment call or risk rating with `[Inference]`.
3. **Keep source files immutable:** Treat `accounts-readonly/` as strictly read-only.
   Save all generated briefs in `briefs/` and outgoing copy in `drafts/`.
4. **Diff before touching trackers or CRM:** Read Google Sheets and CRM records freely,
   but never modify stage, close date, amount, or next steps directly—always present a
   `Field | Current | Proposed | Source` table first.
5. **Draft-only external communication:** Stage customer recaps, nudges, and intros as
   **Gmail drafts** (or Markdown in `drafts/`). Never send an email or create/update a
   customer calendar invite without explicit `"yes"` confirmation.
6. **Concise executive tone:** Lead with buyer outcomes, clear owners, and dates. Avoid
   filler adjectives and unverified superlatives.
