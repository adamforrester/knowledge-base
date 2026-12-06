# Field check — description text under a checkbox or radio label

> Narrow follow-up to `_research/_inbound/2026-10-29-option-row-label-size/`, run 2026-12-05 during the review of KB PR #44. That scan's description tally had four data points split two-two, and its sources were never re-fetched. This run re-checks those four and widens the set, to settle whether the briefs' "one type step smaller and muted" default has field support. Single-agent; findings only.

---

**The question:** in leading design systems, how is the description / helper / hint text under a checkbox or radio label styled relative to the label — (a) one type step smaller and muted, (b) the same size in a muted or secondary colour, or (c) something else? And where does it indent from: the label's start or the control's start?

**Re-confirm:** Carbon (helper-text-01, 12px, `$text-secondary`, under a 14px label) and Primer (FormControl.Caption, body-small, fgColor-muted) as smaller and muted; GOV.UK (hint same size, secondary colour) and Mantine (description same size as label) as same size.

**Add:** Shopify Polaris (web components and Polaris React `helpText`), Adobe Spectrum 2 / React Spectrum S2, Atlassian, Microsoft Fluent 2 (React v9), Salesforce SLDS 2, Uber Base Web, Radix Themes, Chakra UI v3, Ant Design, Material 3, Apple HIG.

**Method:** primary sources first (component stylesheets, recipes and tokens on GitHub), then official docs. Cite each finding to its file or URL with the actual size and colour values. Say plainly where a system has no description slot or does not document one. Mark each finding as verified from source or from docs only.
