# Conceptual Figure 1 Rubric, Drawing Prompt & Overleaf Checklist

## 1. Designing a 3-Second Conceptual `Fig. 1`

In *Nature* / *NMI* short pieces, a tight conceptual schematic outperforms a
2–4 row text-heavy summary table whenever the argument involves a **feedback
loop**, **asymmetry**, **branching capacity**, or **two-sided check**.

- **3-second test**: A busy editor scanning only `Fig. 1` should immediately
  grasp *(a) why the current system breaks* and *(b) what the proposed rule
  changes* — without reading the caption twice.
- **Word ceiling**: Target **~50–100 words total** across the entire figure
  (aim for **≤6 words** per node/box). Never copy-paste full prose sentences into
  boxes.
- **One clean visual hierarchy**: Use either `a / b` panels **or** numbered
  steps `1 → 2 → 3` — never stack overlapping `a/b` + `1/2` labels that obscure
  the causal flow.
- **Restrained *Nature*-house palette**: Limit to 2 core muted colors plus
  neutral grays and 1 purposeful warning accent:
  - Deep slate/navy: `#193649` or `#163E50` (primary structure / text)
  - Muted teal: `#146663` or `#19666B` (proposed fix / checks)
  - Muted brick/amber accent: only for the failure arrow or bottleneck
- **1:1 terminology lock**: Every label inside `Fig. 1` must match the exact
  key terms used in the title and body text (never introduce a synonym in the
  figure alone).
- **Caption discipline**: Sentence case, concise, explains visual encoding and
  takeaway without repeating the entire body paragraph verbatim.
- **Source hygiene**: **Always** keep TikZ/vector source code in a standalone
  file (e.g., `fig1.tex` or `figures/fig1.tex`) included via `\input{...}` so
  `main.tex` stays clean and readable.
- **Typography check**: Inspect rendered PNGs at full zoom for zero clipped
  text, zero overlapping arrows, consistent sans-serif font, and zero awkward
  hyphenation inside narrow boxes.

## 2. External Diagram Prompt Template (for GPT / Codex)

When delegating an initial sketch or vector layout to GPT or Codex, fill in this
exact structure to prevent cluttered, inaccurate infographics:

```text
Create a minimalist, publication-ready conceptual schematic for a Nature Machine
Intelligence [Correspondence / Comment] (print width: [180 mm double-column /
88 mm single-column], flat vector style, white background, generous whitespace,
clean sans-serif font).

Goal (3-second comprehension):
Show [one-sentence core mechanism: e.g., why unchecked generative-AI paper
audits deter open data sharing, and how a two-sided check restores trust].

Layout (single clean hierarchy — do NOT mix a/b with nested 1/2 numbering):
- Panel a — [Short 3–4 word title, e.g., Unchecked AI audits]:
  [Exact arrows and node labels, <= 6 words each]
  Example node 1 -> node 2 -> node 3 (include dashed feedback loop if applicable)
- Panel b — [Short 3–4 word title, e.g., Proposed rule name]:
  [Exact arrows and node labels, <= 6 words each]

Style & Palette:
- Colors: deep slate (#193649), muted teal (#146663), soft warm gray fills
  (#F3F5F7), and subtle muted red (#B44C43) ONLY for the failure arrow.
- No 3D effects, gradients, drop shadows, decorative icons, or clutter.
- Total words inside the diagram: <= 90 words.
- Avoid these inaccurate/vague phrases: [list explicitly, e.g., "table only"
  for closed data, "closed AI", "automated check" instead of generative AI].
- Exact terminology must match the manuscript: [list exact key phrases].
```

**Critique rubric when comparing generated candidates**:
1. Does every arrow accurately represent causality/order?
2. Is the figure *simpler* than reading a paragraph?
3. Are there zero spelling errors, garbled icons, or inaccurate shorthands?
4. Do the two panels visually contrast problem vs solution at a glance?

## 3. Overleaf `Reviewing` & Co-Author Comment Checklist

1. **Before the very first edit**: Switch Overleaf mode from `Editing` to
   **`Reviewing` (`Edits become suggestions`)**. Visually confirm the first
   edit generates a pending suggestion card in the Review panel.
2. **Preserve all cards**: **Never accept, reject, or resolve** any existing
   suggestion card (`0 accepted / 0 rejected` unless the author explicitly asks
   to clear them).
3. **Minimal-span granularity**: For intra-sentence wording, citation, spelling,
   or punctuation edits, change **only the exact altered word/phrase span** —
   never replace an intact sentence just to fix two words. Replace a full block
   only during genuine structural rewrites.
4. **Co-author comments (no shortcuts)**: Read every comment thread on Overleaf,
   verify every factual claim/reference/norm against primary sources and active
   skills, apply minimal tracked edits, and reply concisely to each comment
   thread summarizing what changed (or explaining why a flag remains open).
5. **Two-pass clean build & visual inspection**:
   - Compile twice with the project's intended engine (`pdfLaTeX` / `XeLaTeX`).
   - Verify `0` Errors / `0` Warnings / `0` Info / `0` raw engine warnings /
     `0` Overfull boxes / `0` `??`.
   - Record exact per-file pending suggestion counts from **Review → Overview**.
   - Download the final compiled PDF, render **every** page to PNG, and visually
     inspect page flow (no awkward 2-line spillovers), margins, `Fig. 1`
     crispness, headers, references order, and author/AI disclosures.
