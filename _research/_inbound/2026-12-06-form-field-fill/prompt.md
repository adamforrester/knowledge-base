# Field scan — default text-input fill and how the field boundary meets 1.4.11

> Single-agent scan for KB issue #38 (intake from prism3: the engine made a form field's default fill transparent and moved the field boundary onto its border, and the vault had no position on either). Run 2026-12-06. **This prompt was written after the run**, reconstructed from the scan's own header and scope so the folder follows the run convention. It is a faithful record of what was asked, not the brief the agent was handed verbatim. No external-agent pass; findings only.

---

**The question:** across the major design systems, what is the default fill of a text input — a tinted (filled) container, a border around a page-coloured fill, a border around a transparent fill, an underline, or no drawn boundary — and how does each system meet WCAG 2.x SC 1.4.11 Non-text Contrast (3:1) for the field's boundary at rest? Against which ground is that 3:1 measured: the page, the field's own fill, or anything darker the field may sit on?

**Also record, per system:** the hover treatment (translucent wash or solid fill/border shift) and the disabled treatment (solid, alpha, opacity or transparent), and any alternative appearances (outline, underline, filled, borderless) beyond the default.

**Baseline:** first state what `components/text-field.md` currently says about the field's style, fill and boundary contrast, so the gap is measured against the vault, not assumed.

**Systems:** Material 3, IBM Carbon, Fluent 2 (React v9), Atlassian, Shopify Polaris, GitHub Primer, Adobe Spectrum 2, GOV.UK Design System, USWDS, AWS Cloudscape, Apple HIG and platform APIs, shadcn/ui, Radix Themes.

**Usability evidence:** any primary research on field boundaries or fill (filled vs outlined vs underline vs transparent). Say plainly what each study did and did not test.

**Method:** primary sources only — published token packages and component source (at a stated version), official docs, and the W3C Understanding document for 1.4.11. Compute contrast ratios from the published hex values and say they were computed; mark anything quoted from a system's docs as such. Where a page cannot be read, mark it unverifiable rather than filling the gap from secondary summaries. Close with a tally and a short read of what the field implies for Prism3's transparent default.
