# Notes: Agent harnesses for design systems

Source set: `_source-text/ext-dicapua-design-system-harness.txt` (Robin Di Capua, *A design system harness*, 7 Nov 2026; owner's excerpt), `_source-text/ext-teaching-agents-your-design-system.txt` (*Teaching agents your design system*, author and date not given; owner's excerpt), `_source-text/ext-deloumeau-prigent-state-of-ai-ds-2026.txt` and `_source-text/ext-deloumeau-prigent-state-of-ai-ds-2026-validation-loop.txt` (Kaelig Deloumeau-Prigent, *State of AI in Design Systems — July 2026*, CC BY 4.0, fetched 2026-12-08).

This came out of the Prism3 engine work, where the engine already ships agent skills, an instruction file and a battery of deterministic gates, and the question was what the field calls that whole and how far it has got. It is a research record, not the practice's position. Nothing here is the vault's POV until it is promoted into a numbered file (promotion issue #142).

---

## Per-source reading log

- **Di Capua (owner's excerpt, 7 Nov 2026).** The definition and the vocabulary: a harness is scaffolding, distinct from the system it serves; two mechanisms (progressive disclosure, guardrails); four parts named as a kitchen (map, recipes, ingredients, equipment); two tiers of verification. Short, and mostly the owner's summary; four lines are quoted. No URL, not fetched.
- ***Teaching agents your design system* (owner's excerpt).** The worked example and the only measured results in the set. Five techniques, a companion repo, and an ablation run layer by layer over 8 tasks × 5 runs on three models. Author and URL unknown; nothing in it has been run or verified by us.
- **State of AI in Design Systems (fetched 2026-12-08).** The field census: 21 open-source systems and 6 platforms, 200 affordances, 165 techniques, data collected 2026-07-26/28. Nine findings, four convergences, six divergences and an essay, plus the 31 validation-loop techniques. Primary research with every record linked to the file it came from; it does not rank systems.

The three agree to a striking degree. The blog post is a reduction of Di Capua's frame to running code, and both lean on the survey. They are not three independent confirmations; they are one argument, one experiment and one census.

---

## What a harness is

**The definition we'd adopt.** "A harness is the scaffolding that lets AI agents work reliably with your design system: answering questions about it, building on-system UI, and reviewing work against it. The design system provides the what ... The harness provides the how." (Di Capua, Nov 2026.) The split matters for us because our AI-Compatible POV has always described the *what* made machine-readable (tokens with descriptions, `.ai.json`, components-as-data) and treated AGENTS.md as the one piece of *how*. Di Capua's other line puts the reason the *how* is separate: "Solid engineering makes a system machine-ready ... But readiness is not judgment." (Di Capua, Nov 2026.)

**Two mechanisms.** Progressive disclosure manages context: a small always-loaded surface routes to detail loaded on demand. Guardrails manage constraint: what the agent may not do, and what stops it. Every part below serves one or the other (Di Capua, Nov 2026).

**The four parts.**

- **The map — AGENTS.md and index files.** A router, not a manual. The blog post holds AGENTS.md under 60 lines with five rules and links out to per-task skills, and makes the 60-line limit a build failure. Its generated `llms.txt` indexes the per-component docs, the full exports list and a "Not exported" section that names the hallucination and its replacement ("Box does not exist. Use Stack.") (*Teaching agents your design system*). The survey finds the same shape everywhere it looked: "a compact SKILL.md router plus lazy-loaded reference files", with Carbon's AGENTS.md opening by telling maintainers to keep it short and Cloudscape's at ~20 lines pointing into a 12-file docs index (State of AI in DS, Jul 2026, insights).
- **The recipes — skills.** Per-task procedures the map links to. 18 of 21 systems ship official agent skills, and distribution has settled on `npx skills add` (State of AI in DS, Jul 2026, finding 2). **A naming collision to flag:** Brad Frost's design-system "recipes" are product-specific compositions built from core components, a layer outside the core system (`_source-text/ext-frost-design-system-recipes.txt`). Di Capua's recipes are agent procedures. The vault cites both; a promotion has to pick a word or qualify one.
- **The ingredients — structured data.** The generated docs, the exports list, the token list. The blog post's docs "are generated from source by a build script, never edited by hand" (*Teaching agents your design system*), which is the survey's finding 5 in one sentence: "The best context files are compiled, not written ... Hand-written agent docs rot. These can't." (State of AI in DS, Jul 2026.) This is 30's argument, arrived at from the agent side. (See 30-generated-from-data-documentation.)
- **The equipment — tools and hooks.** A retrieval path and a check. The blog post builds a tiny `ds` CLI first (`docs get`, `docs search`, `exports`, `tokens list`) that redirects known hallucinations, with an optional MCP server sharing the same library functions, and scaffolding through `ds add` (*Teaching agents your design system*). The survey calls the structural version of this the line between leaders and the pack: "Instruction hopes the model complies. Structure checks." (State of AI in DS, Jul 2026, essay.)

**Two tiers of verification.** Di Capua separates them and the other two sources fill each in (Di Capua, Nov 2026).

- **Tier one, in the session: deterministic checks.** The blog post's `ds check` is TypeScript, ESLint and audits with no LLM, run from an edit hook after every file edit, and AGENTS.md makes it the definition of done: "A task is not complete until ds check passes." (*Teaching agents your design system*.) The survey's most common technique is exactly this, 31 of 165 techniques across all 21 systems, and its sharpest version is Astryx's line that the merge-blocking check is deterministic, with "no LLM in the enforcement path" (State of AI in DS, Jul 2026, insights, divergence; validation-loop page). Polaris goes furthest: generated code is typechecked against bundled `.d.ts` files with a bounded three-try repair loop, so the agent "literally cannot emit a component prop that does not exist" (State of AI in DS, Jul 2026, validation-loop page).
- **Tier two, over time: evals against a team baseline.** The blog post keeps tasks as JSON (prompt, target, intent checks), builds a workspace per harness variant, runs the agent headless and scores the check plus intent; `--save-baseline` flags a regression or an improvement larger than one run in n (*Teaching agents your design system*). The survey finds this rare: 8 of 21 records mention evaluation work at all (State of AI in DS, Jul 2026, llms.txt). Where it exists it is the frontier: shadcn's `evals.json`, PatternFly's eval-gated skills with a 1.0 no-false-positive gate, CDS publishing 100% with its skill against 75.0% without on 8 coding and review tasks, Astryx's nightly benchmark that its baseline has won 50 of 91 nights (State of AI in DS, Jul 2026, finding 3; validation-loop page).

**Tool-gating beats prohibition.** The survey separates the two on purpose: prohibition asks the model not to (28 techniques), tool-gating makes it impossible (22) (State of AI in DS, Jul 2026, llms.txt). Its finding 4 is that the strongest systems restructure the task instead of asking nicely. The blog post's CLI redirect is a small instance; its "Not exported" list is the prohibition form, and it names the failure the way the survey says the effective prohibitions do (State of AI in DS, Jul 2026, convergence).

**How it maps onto our four-layer stack.** Our stack is tokens with descriptions, `.ai.json` plus registry, AGENTS.md/CLAUDE.md, and the Figma pipeline. (See 15-ai-in-ds and 30-generated-from-data-documentation.) Layers one and two are the ingredients. Layer three is the map. The Figma pipeline is ingredients delivered to the design tool. What our stack does not name is **the recipes as a deliverable, the equipment, and either tier of verification.** The harness frame says the stack we sell is the half that makes a system machine-ready, and the half that makes an agent reliable is missing from the SOW. That reading is ours; the sources do not address our stack.

---

## The measured results

The only controlled numbers in the set are the blog post's (8 tasks × 5 runs, as pasted; model names as the source gives them).

| Model | Without harness | With harness | Cost per run (without / with) |
|---|---|---|---|
| Haiku 5.5 | 26/40 | 36/40 | $0.007 / $0.006 |
| Sonnet 5.5 | 35/40 | 40/40 | $0.09 / $0.09 |
| Opus 5.5 | 32/40 | 40/40 | $0.18 / $0.16 |

And Haiku one layer at a time: none 26/40 (median 11 turns), docs 35 (10), docs plus CLI 34 (11), docs plus CLI plus AGENTS.md and skills 38 (8), full with hook 36 (8) (*Teaching agents your design system*).

**What we read from it.**

- **The harness lifted every model and cost nothing.** Every model gained, the two larger ones to a clean 40/40, and cost per run held or fell, because a routed agent takes fewer turns (11 to 8 for Haiku).
- **The cheapest model gained most.** Haiku went from 26 to 36. A harness narrows the gap between a cheap model and an expensive one, which is a cost argument a client will understand faster than an architecture one. That reading is ours.
- **The generated docs did most of the work.** 26 to 35 from docs alone. This is the strongest single piece of evidence in the vault that 30's compiled-docs architecture pays off for agents, and it comes from a source with no stake in our architecture.
- **A tool nobody points at is invisible.** The CLI alone moved nothing (34); it helped only once AGENTS.md and the skills routed the agent to it (38). The map is what makes the equipment usable.
- **The hook caught nothing.** The runs were already clean, so the full harness scored 36 against 38 without the hook, which is inside run-to-run noise at five runs a task. Tier one did not earn its keep on these tasks. It may on harder ones, on maintenance work or on a weaker map; the experiment does not say.

**The survey's measured results agree in direction.** CDS: 100% with its skill against 75.0% without, the widest gaps on a deprecated-component trap (17%) and illustration sizing (40%). Astryx: a one-paragraph re-read pass cut raw-CSS escapes "roughly fourfold" against 11–13% of runs with rules alone, and the cheap arm shipped over the forceful one. Atlassian: MCP and skill landed close (~80% token use, ~35–36 turns) while DESIGN.md used "92% more tokens" than MCP, with "2.7x the variance", and "frequently caused agents to re-create components rather than use the existing system" (State of AI in DS, Jul 2026, validation-loop page). The Atlassian result bears on 15's `design.md` brief: a portable design file is a guide to re-implementing a system, not to using one.

**Limits on all of it.** The blog post is one author's harness on one system with eight tasks, unverified by us and with no URL. The survey's numbers are each team's own, quoted from their repos and blogs. No source measures an agent working in Figma, maintaining existing code or using a token-only system, which is the gap already registered in 09 §1.43.

---

## The survey's adoption numbers

All counts from the 21 open-source systems, snapshot of 2026-07-26/28 (State of AI in DS, Jul 2026). The report asks that counts not be rounded or extrapolated, and that absence in a summary not be read as absence in the data.

- **Maturity:** 15 ai-native, 5 invested, 1 emerging (USWDS). The field is `ai_maturity`; "AI-ready" is not a field.
- **Official MCP server:** 18 of 21 (Cloudscape, Nord and USWDS lack one). The systems table counts 20 with at least one MCP record because it includes community servers; quote 18 for official.
- **Official agent skills:** 18 of 21 (the systems table counts 19 with any skill record); 12 document `npx skills add`; 2 serve skills from `/.well-known/skills/`.
- **llms.txt:** 15 of 21, "and it is not what separates the leaders".
- **Repo agent files (AGENTS.md / CLAUDE.md):** 16 of 21. **Editor rules:** 9. **CLI:** 9. **Registry:** 11. **Storybook integration:** 14. **AI docs page:** 15.
- **Figma Code Connect:** 3 of 21 (CDS, Carbon, Primer), against 248 public repos carrying the package.
- **Any evaluation work mentioned:** 8 of 21.
- **The 165 techniques:** validation loop 31, prohibition 28, curated context 23, tool-gating 22, token enforcement 15, exemplars 11, instruction files 11, registry metadata 9, scaffolding 7, design–code mapping 4, other 4.

**Three numbers that move the practice's claims.** 16 of 21 ship repo agent files, which strains 30's line that the AGENTS.md/CLAUDE.md layer is "unique IP" the practice "can claim publicly"; it is now the field's baseline, and what might still be ours is how we write and verify it. 3 of 21 ship Code Connect, which tempers the case for defaulting it (09 §1.7) as field practice, though not as a recommendation. 8 of 21 mention evals, which says the second verification tier is where a practice can still lead.

---

## Where this lands later (not edited here)

A class P promotion, tracked as #142. Proposed targets, checked against `index.md`:

- **15-ai-in-ds, §AI-ready DS architecture.** The harness as the frame over the four-layer stack: map, recipes, ingredients, equipment, two-tier verification. Tool-gating versus prohibition belongs beside §Prompt strategies for token-compliant code. The measured results extend §Measuring readiness, not asserting it. The Atlassian DESIGN.md finding qualifies §The design brief as a file.
- **30-generated-from-data-documentation.** The docs-alone ablation (26 to 35) and the survey's "compiled, not written" finding as evidence for the architecture; the AGENTS.md "unique IP" line revisited against 16 of 21.
- **34-mcps-for-ds-practice.** CLI first, MCP as a thin layer over the same library functions; the survey's convergence on read-only retrieval (search docs, get component docs, list tokens) as the shape of the per-engagement custom DS MCP.
- **32-auditing-design-systems, §2.9.** The layer-by-layer ablation and the baseline-regression flag as method for the agent-readiness lane.
- **09.** §1.43 connects (none of the sources reach past the cold code build). §1.33 and §5.21 get the llms.txt count. A new entry is due for the gap below.
- **GLOSSARY.** *Harness*, and the *recipes* collision with Frost.

---

## The gap this surfaces

**The harness as a deliverable.** The practice has no position on whether an engagement ships a harness, as distinct from the machine-readable system. That covers whether skills are an itemised deliverable, whether a deterministic check and its edit hook ship with the system, whether an eval suite and its baseline ship, and who owns that baseline after handoff, when model releases will move the numbers without the system changing at all. 09 §1.43 registers what agent-readiness *measurement* cannot reach; this is the prior question of what we *build and hand over*. Tracked as intake #143; a `09` entry (next free number in §1, currently 1.47) is due when that issue is worked, and lands as class G or P depending on whether it states a position.

---

## Before anyone quotes this

- Find URLs for the two pasted articles, and the author of *Teaching agents your design system*. Until then cite them as the owner's excerpts.
- The model names in the results table are as pasted. Confirm them against the post.
- Use 18 of 21 for official MCP servers, not the table's 20.
- The survey is a July 2026 snapshot that says its subject moved fast through 2026. Re-fetch a system's record before saying it lacks something.
