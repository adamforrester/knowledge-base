# Field scan: what color a dialog is in dark mode, and how dark the page behind it is

> Single-agent scan, run 2026-12-22. This is the brief the run worked from, lightly trimmed. No external-agent pass.

---

**The question:** what color is a dialog in dark mode, and how dark are the field's page backgrounds?

**Start from** the findings recorded on the public issue prism-ds/prism3#3103 (comment of 2026-12-22, "Research: what color should a dialog be in dark?"). Re-check every value from each system's published package or official docs, and record the package version and file.

**Finish what that pass left open:** Material 3 (the dialog's container role in light and dark), Carbon, Spectrum, Fluent 2, Ant Design in light, Apple's system values, shadcn/ui, and Polaris if it has dark.

**For each system:** page and dialog in light, dark and high contrast; the OKLCH lightness of both and the contrast between them; scrim color and strength; border or ring on the dialog; shadow in dark.

**Mark each value** [S] sourced or [J] judged.

**Say** where the systems agree, where they split (Primer's dialog is darker than its page and held by a border), and what a system with a near-black page should do. State plainly what could not be verified.

**Constraints:** read downloaded packages, never execute them. New `_inbound/` files only; no numbered-file edits. End with a "Where this could land" list.
