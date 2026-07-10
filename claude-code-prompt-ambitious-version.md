# Task: Expand the "Ambitious version" section of the Agent Foundations Org Draft

You are working in the `formalize` repo. Your job is to expand and edit the **"Interconnected open problems"** portion of the **"Ambitious version"** section in `Agent Foundations Org Draft.docx`, editing the .docx in place.

The doc proposes an agent foundations research team (read the Main section at the top of the doc first to understand the org). The ambitious version describes what the org might eventually scale to: a web of interconnected open problems where researchers and fellows tackle different parts of the graph and draw further connections. The "Interconnected open problems" section describes the nodes of that graph. One area — **Abstractions/Ontology identification** — is already fully written and serves as the exemplar for everything else. The remaining areas range from partially written (Territory-first agent foundations) to bare pointer stubs (Modular agent design, Alignment strategies, Misc/Cooperative AI and mechanism design). Your task is to bring the rest up to the exemplar's standard.

## Phase 1 — Deep research (mandatory, before writing anything)

Read the entire vault. Every research direction mentioned in the outline has supporting material somewhere in this repo, and much of it is written in terse note form that you must reverse-engineer by cross-referencing. Do not skip files because they look short — the short ones often carry the load-bearing framings.

Reading list (convert docx via `pandoc -t markdown`, PDFs via `pdftotext` or page rasterization):

- `Agent Foundations Org Draft.docx` — the target doc. Read Main, Details, and the full Ambitious version outline. Study the Abstractions/Ontology identification section especially closely: it defines the target length, structure, and voice.
- `Fellowship projects.docx` — 20 numbered project descriptions in polished prose. These are the closest stylistic siblings to what you're writing and the richest source of faithful technical descriptions. The outline references projects by number (e.g. project 10 for decision theory, project 14 for computational uncertainty and meta-learning); read all 20, since many others bear directly on sections that don't cite them (e.g. 1, 7, 16–19 on territory-first; 6, 12, 13, 15 on modular agents; 8, 9, 20 on cooperative AI).
- `Project descriptions.docx` — longer-form descriptions including the AIT/function-pointer account of ontology identification, the misrepresentation & empowerment project (the sole source for "Alignment strategies"), and learning across meta-levels.
- `open problems/` — a Notion export of the open problems vault. Read every page recursively, including deeply nested ones (Ontology identification & reuse and its children, Computational uncertainty and its children, RSI and meta learning + V2 + the function pointers subtree, Information-theoretic emergence of continuity + Formalization ideas subtree, Information theory / Natural latents details, Generalized statistical mechanics, General Agency, (open source) Game theory, Other, alignment, Implementation). These are terse working notes; their meaning often only becomes clear after you've read the polished docs above.
- `mechanism_architecture_outline.md` — the mechanism design stack (recursive decision markets, crime futarchy, consensus substrate). Source material for the mechanism design bullet.
- `Entanglement_free_SPI.pdf` — source material for the entanglement-free SPI bullet.
- `optimization-thermodynamics-v2.pdf` — relevant to territory-first (thermodynamic constraints, algorithmic thermodynamics, resource theory).

As you read, build a scratch map (in a working file outside the repo tree or in memory) from each outline bullet to the vault materials that ground it. For each direction, write down in your own words: the motivation, the core formal idea, and the candidate formalization moves. This reconstruction is what you'll draft from — not the raw notes.

The vault is the source of truth. You may follow links referenced inside the vault (e.g. the LessWrong misrepresentation post cited in Project descriptions) to sharpen your understanding, but every claim in your output must be grounded in what the vault materials actually say or clearly intend. Do not import your own background knowledge to fill gaps, do not embellish, and do not invent connections.

## Phase 2 — Confidence gate

Before drafting, go through every direction/subproblem in the outline and classify it:

- **Confident**: you can state the motivation, the core idea, and the intended formalization moves, and you can point to the specific vault materials that support each. Multiple sources triangulate to the same picture. You could defend every sentence you'd write by citing a file.
- **Not confident**: the notes are too terse, you'd be guessing at intent, sources seem to conflict, or your reconstruction relies on your own extrapolation rather than the materials.

Only "confident" directions get expanded. For anything not confident: **keep the original bullet completely untouched, verbatim**, and add a brief inline flag immediately after it in italics, e.g. *[not expanded — could not confidently reconstruct this direction from the vault materials]*. Do not paraphrase, tidy, or partially expand it. A faithful terse bullet is strictly better than a fluent misrepresentation — this is the single most important constraint of the task. It is fine, and expected, if some bullets end up flagged.

This gate applies at the sub-bullet level too: within a confident area, an individual sub-direction you can't ground gets left as-is and flagged, while its siblings get expanded.

## Phase 3 — Drafting

### Scope

- **Do not touch**: Main, "Satya's situation", Details, the two intro bullets of Ambitious version (graph of problems; osmosis), and the entire Abstractions/Ontology identification section including its Connections paragraph.
- **Clarify and expand**: Territory-first agent foundations. This section is partially written — preserve its existing content and intent, but sharpen the prose, resolve the visibly unfinished parts (e.g. the embedded-optimization sub-bullet cuts off mid-sentence: "Understand what sorts of 'subsystems' in a dynamic bayesian network"), and expand where the vault supports it (emergence of continuity has an entire subtree plus fellowship project 1; the thermodynamics bullet has project 7, 16, the Generalized statistical mechanics page, and optimization-thermodynamics-v2.pdf behind it).
- **Expand from stubs**: Modular agent design, Alignment strategies, Misc/Cooperative AI and mechanism design. Replace the pointer bullets ("Fellowship project 14, search vault", "project descriptions", etc.) with actual descriptions synthesized from the pointed-to materials. The pointers themselves should not survive into the final text — they are instructions to you, not content.

### Style and length

The finished text must be indistinguishable in voice from the Main section and the Abstractions/Ontology identification section. Concretely:

- Structure each area the way Abstractions does: bolded subproblem headings (e.g. **Dynamic context:**, **Ontology shifts:**) where the area naturally decomposes, each followed by 2–4 bullets of one to three sentences.
- Each bullet does real work: state an idea precisely, then gesture at the formalization route. The Abstractions section's pattern is intuition → what this corresponds to in Shannon information theory / AIT / the relevant formal setting → what object or objective would pin it down. Follow that pattern where the material supports it.
- Concise but not compressed to the point of opacity — the reader is a strong prospective researcher or funder who hasn't read the vault. Roughly match the Abstractions section's total length per area; do not balloon any area to 2× that length even if the vault is rich, and don't pad thin areas to reach it.
- Plain declarative register, first-person plural where the exemplar uses it ("We need a theory that...", "We may want..."). No hype, no filler, no "exciting", no meta-commentary about the org. Bold technical terms sparingly, matching the exemplar's habit (e.g. **stochastic contribution relations**, **dynamic Bayesian networks**).
- End an area with a **Connections:** paragraph only where genuine, vault-grounded connections to other areas of the graph exist (the graph structure is the point of the ambitious version, so surface real edges — but never manufacture one). The Abstractions section's Connections paragraph is the model: one short paragraph, specific, no more.

Before editing the docx, write your complete draft of the new section text into a scratch markdown file and re-read it side by side with the Abstractions section and Main. If a passage would let a reader tell which author wrote it, revise it.

## Phase 4 — Editing the .docx

Edit `Agent Foundations Org Draft.docx` in place, preserving everything outside the target section byte-for-byte where possible:

1. Work on a copy first; only overwrite the original after verification passes.
2. Recommended route: `unzip` the docx, edit `word/document.xml` directly, re-zip (`zip -Xr`). Word fragments text across many `<w:r>` runs, so locate paragraphs by distinctive substrings and reconstruct full paragraph text before matching. Reuse the paragraph properties (`<w:pPr>`, numbering references, styles) of existing bullets at the same level so new bullets render identically to old ones. `python-docx` is acceptable instead if you verify list formatting matches.
3. Verify: convert the edited docx to text/PDF and check (a) the new section renders with correct bullet nesting and bolding, (b) Main, Details, the intro bullets, and the Abstractions section are unchanged, (c) every not-confident bullet survives verbatim with its flag, (d) the file opens cleanly (no XML corruption — validate by round-tripping through `pandoc` or LibreOffice).

## Final report

When done, report to the user: which directions were expanded and from which sources; which bullets were left untouched and flagged, with one sentence each on why confidence was insufficient; and any places where vault materials appeared to conflict or where you made a judgment call about intent.
