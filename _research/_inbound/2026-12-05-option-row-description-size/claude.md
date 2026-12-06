# Raw findings — description text under a checkbox or radio label

Field check, 2026-12-05. Single-agent (Claude, web fetch of primary sources); there is no external-agent pass. Recorded as delivered.

**Two corrections to the 2026-10-29 scan:** Mantine's description is 2px smaller than the label, so it moves from "same size" to "smaller and muted". Carbon's colour token is `$text-helper`, not `$text-secondary`.

| System | Label | Description | Colour | Indent | Source | Verified from |
|---|---|---|---|---|---|---|
| Carbon v11 | `body-compact-01` (14px) | `helper-text-01` (12px) | `$text-helper` | Control's start (full-width div under the wrapper, no inline padding) | carbon-design-system/carbon `packages/styles/scss/components/form/_form.scss` l.221–230; `checkbox/_checkbox.scss` l.71; `react/src/components/Checkbox/Checkbox.tsx` l.160 | Source |
| Primer React | 14px (`body-medium` default) | `--text-body-size-small` (12px) | `--fgColor-muted` | Label's start (caption inside `.LabelContainer`) | primer/react `packages/react/src/FormControl/FormControlCaption.module.css`; `FormControl.tsx` l.188–191 | Source (label size from the default token, not re-read) |
| GOV.UK Frontend | 19px (`govuk-label`) | `govuk-font($size: 19)` | `functional-colour(secondary-text)` | Label's start (`padding-left` = label padding + touch target) | alphagov/govuk-frontend `components/hint/_mixin.scss`; `checkboxes/_mixin.scss` l.108–114 | Source |
| Mantine | `--label-fz`, default `font-size-sm` (14px) | `calc(font-size-{size} - 2px)` (12px at sm) | `--mantine-color-dimmed` | Label's start (`padding-inline-start: var(--label-offset-start)`) | mantinedev/mantine `utils/InlineInput/InlineInput.tsx` l.116; `components/Input/InputDescription/InputDescription.tsx` l.40–43; unpkg `@mantine/core/styles.css` | Source |
| Polaris React (`Choice` `helpText`) | `Text variant="bodyMd"` | `Text`, no variant (inherits the same size) | `tone="subdued"` | Label's start (`padding-left: calc(space-200 + 18px)`) | Shopify/polaris `polaris-react/src/components/Choice/Choice.tsx` l.153–170; `Choice.module.css` `.Descriptions` | Source |
| Polaris web components (`s-checkbox details`) | not stated | not stated | not stated | "below the field" | shopify.dev/docs/api/app-home/polaris-web-components/forms/checkbox | Docs only; slot exists, styling undocumented |
| Spectrum 2 (React Spectrum S2) Checkbox `description` | `controlFont()` by size (M = 14px `ui`) | Standalone: same size. Inside CheckboxGroup: one size smaller (`smallerSize`, M → S) | `neutral-subdued` | Standalone: grid column 1 (control's start). In a group: column 2 (label's start) | adobe/react-spectrum `packages/@react-spectrum/s2/src/Checkbox.tsx` l.195–201, 270–283; `Field.tsx` `helpTextStyles` l.384 | Source. S2 Radio has no description slot. |
| Atlassian, Fluent 2 v9, Chakra v3, Radix Themes, Ant Design, Base Web, Material Web (M3) | no per-option description slot | — | — | — | unpkg `@atlaskit/checkbox` and `@atlaskit/radio` `types.d.ts`; fluentui `react-checkbox` and `react-radio` `*.types.ts`; chakra `components/checkbox` (parts: Root, Control, Indicator, Label, Group); antd `checkbox/Checkbox.tsx`, `radio/interface.ts`; baseweb `src/checkbox/types.ts` (aria-describedby caption id only); material-web `checkbox.ts` (aria-description only) | Source |
| SLDS | no per-option slot; form-element-level `slds-form-element__help` (`$font-size-2`), used for errors | — | — | — | salesforce-ux/design-system `ui/components/form-element/base/_index.scss` l.76–81 | Source is SLDS 1; SLDS 2 docs did not render as text, so SLDS 2 is unchecked |
| Apple HIG | not documented | — | — | — | — | Not checked beyond that |

## Tally (derived from the rows above)

| question | finding |
|---|---|
| smaller and muted | Carbon, Primer, Mantine; Spectrum 2 inside a group |
| same size, muted | GOV.UK, Polaris React; Spectrum 2 standalone |
| context-dependent | Spectrum 2 (smaller in a group, same size standalone) |
| no per-option description slot | Atlassian, Fluent 2, Chakra v3, Radix Themes, Ant, Base Web, Material Web, SLDS |
| slot, styling undocumented | Polaris web components |
| indented to the label's start | Primer, GOV.UK, Mantine, Polaris React; Spectrum 2 in a group |
| starts at the control | Carbon; Spectrum 2 standalone |

## Caveats

- Polaris React is being superseded by Polaris web components, which are not open source, so its "same size" reflects the legacy implementation.
- S2 Checkbox's `description` looks recent; its commit history was not read.
- The S2 standalone column-1 placement is read from the `gridColumnStart` style, not rendered.
- The colour tokens are all secondary or muted roles, but their contrast differs: Carbon's `$text-helper` (gray-60) is lighter than `$text-secondary` (gray-70).
- "No slot" means no description on the control itself. Several of those systems put helper text on the group or field instead (Fluent `Field hint`, Chakra and Radix checkbox cards).
