# Figma live facts: capture

**Single-agent capture, Claude only, run 2026-12-22. RAW: not reviewed.** We measured nothing in Figma ourselves. Every live result below was measured by the prism-ds/prism3 project and is reported second-hand.

**How the sources were read, because it limits what this run can claim.** The GitHub API was not available for prism-ds/prism3 in this session. We read two things instead:
- **Repository files** on public branches, read directly through git. These are the stronger source.
- **Issue and pull request pages**, through a page-fetch tool that cut off or summarized the longer ones. Anything resting only on this is marked **(page tool)**.

**Status marks.** **Live** = the source says it was seen in a real Figma file. **Inferred** = the source reasons to it. **Not captured** = we could not read it.

| # | Fact | Status | Already in `12-figma-practice.md`? |
|---|---|---|---|
| 1 | Growing a child down a hugging column with a bound minimum height freezes the column | Live, on a stand-in | No |
| 2 | A native slot had a new layer id after an update that moved it | Live | No |
| 2b | Leaving the component is what causes it | **Inferred** | No |
| 3 | The mode picker shows for hidden variables | Live, details not read | No |
| 3b | Which `_` names hide a part from Assets | **Not captured** | Partly; see §3 |
| 4 | Bound fractional line heights move some text by 1px | Live, details not read | Partly; see §4 |

---

## 1. A hugging column with a bound minimum height can freeze (#1758)

**What happens.** Take a vertical auto-layout frame that hugs its height, bind its minimum height to a variable, and set a child to grow down it. The frame stays at the minimum. Longer text is cut off, and lowering the variable doesn't shrink it.

**The trap.** `layoutSizingVertical` still reads `HUG` throughout. A script that reads the sizing back sees nothing wrong. Only the measured height shows it.

**Measured live, 2026-12-22.** The test was a scratch file with stand-ins built to each part's layout, and a component minimum height bound to a variable at 44. Heights were read on an instance, in pixels:

| Shape | One line | Five lines | Back to one line | Variable set to 36 | Result |
|---|---|---|---|---|---|
| Hugging column, child grows down it | 44 | 44, text cut off | 44 | 44 | **Freezes** |
| Hugging column, centered, child hugs | 44 | 82 | 44 | 36 | Safe |
| Row, child stretched across its height | 44 | 82 | 44 | 36 | Safe |
| Hugging row, indicator stretched across it (segment) | 44 | 88 | 44 | 36 | Safe |
| Hugging row with a 1px border, end slot stretched (tag) | 44 | 82 | 44 | 36 | Safe |

**Sources.**
- **#1758**, comment 7938612795 (page tool): the full table.
- **Branch `claude/1758-bound-floor`** at `6e0121a4`, read directly: `packages/engine/lint-fill-under-hug.ts` and `docs/progress/pending/claude-1758-bound-floor.md`. These confirm the freeze, the `HUG` reading, the centered-column numbers and the segment's 44 to 88. The tag's numbers and the row alternative's exact heights rest on the page tool.

**Related, from the same file header.** Widths have their own version of the fault: stretching a child across a column that hugs its *width* turns that width fixed. Stretching across a hugging *row's height* did not freeze in an earlier live check (#3014, 2026-11-02).

**Not covered by the test:** sets built by the real plugin, a tab with a badge or leading icon, and the focus ring.

**The working rule [our reading]:** inside a hugging frame with a bound minimum, let children hug and use alignment to place them. Test by changing the content and reading the height, never by reading the sizing mode.

---

## 2. A native slot can come back with a new layer id (#5726, #5047)

**What was seen live.** An in-place update moved a component's native slot into a newly added frame. Afterwards:
- The slot's layer had a **new id** in all 10 variants, and in both placed instances checked (the instances: page tool).
- The slot's **property id was unchanged**.
- **Content survived:** a list typed into a placed instance was still there.
- The update also logged 10 `ABSENT` notes for the slot's children, one per variant, though the slot was present.

**What is not confirmed.** The plugin filled the new frame while it was still loose on the page, so the slot was briefly outside its component. The project thinks that is the cause. Its own notes say the following are **inferred, not seen live**:
- that leaving the component is what triggers the new id;
- that the slot turns into a plain frame on the way;
- that a slot moved *within* its component keeps its id.

If Figma gives a new id on any move, the proposed fix (put the frame in the component first, then move the slot) won't be enough. PR #5789 carries that fix and says it should not merge until a live check passes. We found no record of that check having run.

**Sources.**
- **#5726**, comment 7940284697 (page tool): the live check.
- **#5047**, comment 7942063950 (page tool): the likely cause, from reading code.
- **PR #5789** description (page tool).
- **Branch `claude/banner-action-placement`** at `90bc15ae`, `docs/progress/pending/claude-banner-action-placement.md`, read directly.
- **Branch `claude/update-keeps-slot-in-component`** at `4465d6d8`, `docs/progress/pending/claude-update-keeps-slot-in-component.md`, read directly.

**The working rule [our reading]:** key automation to a slot's property id, not its layer id. That holds whichever cause turns out to be right.

---

## 3. Hidden variables and the mode picker (#5510)

**The mode picker still shows.** In a collection whose variables are all hidden from publishing and have no scopes, the mode picker still appears in a file that uses the library. The variables themselves are not offered in any value picker. The source credits "live test part 2" on #5510.

**Source.** Branch `claude/rtl-scripts-setting` at `3ad81306`, read directly: the header of `packages/engine/emit-figma-script.ts`, and `docs/10-figma-materialization.md` §2.

**What this means [our reading].** Hiding variables hides the values, not the axis. A collection's mode names are visible to designers, so name them for designers.

### Which underscore names hide a part from Assets: not captured

We could not read this result. The page tool stopped partway through a 2026-12-21 comment on #5510 and never reached the later ones. **We are not reporting an answer.** What we could read nearby:

- **prism3 treats a `_` component set as unpublished.** `packages/engine/lint-naming.ts` on `main` says "Figma publishes no `_` set", and uses it to rule out `_` names for parts a designer must insert. This is a stated rule, not the new measurement.
- **Figma's Help Center documents prefixes for publishing only** (*Hide styles, components, and variables when publishing*, read 2026-12-22, page tool). For variable collections, it says to "prefix the collection name with `_` or `.`". For components it mentions only the period. It doesn't say either prefix hides a component from the same file's Assets panel.

**Where file 12 stands.** Under "Naming" it says `_` hides a sub-component from the consumer's asset panel, and that `.` hides from the asset panel *and* excludes from publishing. Later, under deprecation, it says renaming with `_` hides a component from publishing. So the file implies a difference between `_` and `.` in one place and drops it in another. The missing #5510 result may settle it.

---

## 4. Bound line heights should be whole pixels (#5510)

**What was seen live, 2026-12-22.** Binding line heights as pixel values that kept their fractions moved **21 of 92 Latin text styles by 1px**. Bound whole pixels moved none.

**The source's explanation.** Figma binds a line height only as pixels. It rounds a *percentage* line height to a whole pixel when it draws. Our reading is that a bound fraction isn't rounded the same way, so a style that looked right as a percentage shifts once it is bound. Letter spacing is different: Figma draws its fractions, so those can stay.

**Sources.** Branch `claude/rtl-scripts-setting` at `3ad81306`, read directly: the `emit-figma-script.ts` header, `docs/progress/pending/claude-rtl-scripts-setting.md` and `packages/engine/lint-lineheight-bake.ts`.

**Limits.**
- We could not read the original measurement on #5510, so the fonts, sizes and method are unknown to us.
- PR #5774, which builds this, says its own live check of the finished plugin has not been run (page tool). The 21 of 92 figure comes from an earlier test.

**Where file 12 stands.** It already says `lineHeight` binds as pixels only and that the pipeline should produce a pixel value per role and per mode. It doesn't say to round that value.

---

## Open

1. **Read the #5510 comments from 2026-12-21 onward** for the underscore result and the two measurements in §3 and §4.
2. **Confirm the slot cause live:** move a slot within its component, then out and back, and compare ids.
3. **Repeat the freeze test on a real component set**, not a stand-in.

---

## Where this could land

- **`12-figma-practice.md`**
  - Auto Layout: the freeze, the safe shapes, and testing by height.
  - Base components and slots: property id over layer id, once the cause is confirmed or with the caveat attached.
  - Published vs. unpublished: the mode picker stays visible.
  - Naming: `_` against `.`, only after the #5510 result is read.
  - Typography variables: round bound line heights to whole pixels.
- **`31-color-systems.md`** and **`components/dialog.md`**: nothing from this run.
