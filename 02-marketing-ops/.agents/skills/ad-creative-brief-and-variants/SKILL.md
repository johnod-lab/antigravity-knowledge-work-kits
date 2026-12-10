---
name: ad-creative-brief-and-variants
description: >-
  Generates brand-safe marketing ad image concepts, multi-format creative briefs,
  logo-safe composited ad variants (1:1, 4:5, 16:9, 9:16), and a side-by-side
  HTML review contact sheet using brand-kit-readonly/ tokens, official logos,
  and an approved Messaging Doc or channel kit. Use when producing paid social,
  display, or event promo ad images for Brand and Legal review. Don't use to
  upload live ad campaigns, distort official logos, depict real unconsented
  individuals, or include unverified claims in ad headlines.
---

# Brand-Safe Marketing Ad Images & Multi-Format Variants

1. **Load visual tokens & verified claims (read-only):**
   - Read `brand-kit-readonly/voice-and-claims.md` for approved hex palette, typography,
     banned buzzwords, logo clear-space rules, and required ad disclaimers.
   - Locate official vector logos in `brand-kit-readonly/logos/` (never ask a generative
     image model to freehand-draw or redraw a company or partner logo).
   - Pull approved headlines, subheads, and CTAs strictly from the campaign's verified
     Proof Point Table (`drafts/<campaign>/channel-kit.md` or Messaging Doc); tag any
     unverified stat `[Needs Proof]` and block it from ad copy until resolved.
2. **Generate clean background/concept art with reserved safe zones:**
   - Use Google Antigravity's built-in image generation (or Vertex AI image models via
     approved connector) to generate clean photography, editorial illustrations, or
     on-palette abstract backgrounds matching your brand style—explicitly leaving clean
     negative space for headlines, CTA buttons, and vector logo placement, with zero
     baked-in AI text, zero fake UI screenshots, and zero recognizable real-person faces.
   - Save raw generated backgrounds under `drafts/<campaign>/ads/backgrounds/` with their
     exact prompt log (`prompts-used.md`) and SynthID / provenance notes for Creative Ops.
3. **Composite official logos & exact proof-checked copy across 4 ad formats:**
   - Render crisp HTML/CSS/SVG ad variants (or export specs via Figma MCP) combining the
     generated background, official SVG logo from `brand-kit-readonly/logos/`, and exact
     proof-checked headline (`<= 8` words), subhead (`<= 14` words), and CTA across:
     - `1:1` Square Feed (`1200x1200`)
     - `4:5` Mobile Portrait (`1080x1350`)
     - `16:9` Landscape / Display (`1200x628`)
     - `9:16` Vertical / Story (`1080x1920`)
   - Enforce contrast (`>= 4.5:1`), safe margins, and zero text overlap or clipping.
4. **Build a Brand & Legal review contact sheet (draft-only):**
   - Save `drafts/<campaign>/ads/review-sheet.html` displaying all rendered variants side
     by side alongside a verification table (`Variant | Format | Headline & Proof Source | Logo Integrity Check | Legal/Brand Sign-Off`).
   - Support iterative annotation feedback on individual variants before final export—never
     upload to ad managers or publish live creatives without explicit `"yes"`.
