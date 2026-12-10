# Workspace Rules: Marketing & Content Operations Workbench

1. **Enforce brand voice strictly:** Follow `brand-kit-readonly/voice-and-claims.md` on
   every external draft. Avoid banned buzzwords, unverified superlatives ("best-in-class,"
   "revolutionary," "guaranteed"), and vague filler copy.
2. **Claim-Evidence Rule:** Every product capability, benchmark, or customer metric must
   cite an approved Messaging Doc, verified public URL, or row in the Proof Points Sheet.
   Tag any unsupported claim `[Needs Proof]`—never invent or extrapolate statistics.
3. **Zero unauthorized logos, names, or pre-GA details:** Never include customer names,
   logos, quotes, or unannounced roadmap items in external drafts unless explicitly listed
   as `Approved for External Use` in `brand-kit-readonly/`.
4. **Keep reference folders immutable:** Treat `brand-kit-readonly/` and `research-inbox/`
   as strictly read-only. Save signal digests and audits in `campaigns/` and channel copy
   variants in `drafts/<campaign>/`.
5. **Diff before touching shared trackers:** Read Google Sheets (Positioning Matrix,
   Website Copy Tracker, Launch Calendar) freely, but never overwrite live cells directly—
   present a `Sheet/Tab | Row/Cell | Current | Proposed | Exact Source` diff table first.
6. **Draft-only external publishing:** Never send campaign emails, update live web pages,
   or publish social posts autonomously. Stage review-ready assets in `drafts/<campaign>/`
   or **Gmail drafts** awaiting explicit `"yes"` confirmation.
7. **Brand-safe ad images & logo integrity:** Never let generative image models redraw
   official logos, invent product UI screenshots, depict real unconsented people, or
   bake unverified stats into paid ad images. Generate clean, text-free visual concepts
   using `brand-kit-readonly/` palette rules, composite official SVG logos from
   `brand-kit-readonly/logos/` with proof-checked copy, and stage all multi-format
   variants in `drafts/<campaign>/ads/` for Brand and Legal sign-off.
