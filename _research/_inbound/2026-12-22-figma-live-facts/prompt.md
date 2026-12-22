# Figma live facts: how Figma itself behaves, measured on real files

> Single-agent capture, run 2026-12-22. This is the brief the run worked from, lightly trimmed. No external-agent pass.

---

**The job:** record facts about Figma's own behavior that were measured live in the last two days and written up on the public repository prism-ds/prism3. Read the source comments and cite them by issue.

**The facts to capture:**
1. A child that grows down a hugging column with a bound minimum height freezes while its sizing still reads HUG. Which shapes are safe? (#1758)
2. A native slot gets a new layer id when it leaves its component during an update. The cause is not confirmed live; say so. (#5726, #5047)
3. A variable mode picker appears in a file that uses a library even when its variables are hidden from publishing. Which underscore names hide a part from Assets? (#5510)
4. Bound text line heights that aren't whole pixels move text by 1px. (#5510)

**Also:** if `12-figma-practice.md` already says one of these, note it.

**Constraints:** new `_inbound/` files only; no numbered-file edits. prism-ds/prism3 is read, never written. End with a "Where this could land" list.
