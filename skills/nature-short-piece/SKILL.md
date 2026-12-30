---
name: nature-short-piece
description: >-
  Draft, structurally upgrade, de-jargon, redesign conceptual figures for, and
  revise short opinion/governance manuscripts targeting Nature, Science, and
  flagship subjournals (Nature Machine Intelligence, Nature Human Behaviour,
  Nature Medicine, Nature Methods, Nature Computational Science) — including
  Correspondence, Comment, World View, Policy Forum, and Perspective formats.
  Activate whenever the user writes, audits, polishes, simplifies, renames,
  builds a Figure 1 for, or resolves co-author comments on such a manuscript
  (including Overleaf Reviewing/Track Changes workflows).
---

# Nature & Flagship Short-Piece Writing Standard

Distilled from iterative *Nature Machine Intelligence* (NMI) Correspondence and
Comment revisions. Pair this skill with
`~/.gemini/config/skills/revise-paper/SKILL.md` for baseline
LaTeX, copyediting, BibTeX, and Track Changes hygiene.

## 1. Target Bar & Benchmark-First Workflow

- **Hold the flagship bar strictly**: Benchmark against *Nature* / *Science*
  main journals and flagship subjournals (*Nature Machine Intelligence*,
  *Nature Human Behaviour*, *Nature Medicine*, *Nature Methods*,
  *Nature Computational Science*). Do **not** dilute the bar to
  *Nature Communications*, *Scientific Reports*, or *Scientific Data*.
- **Learn from real published models first**: Before drafting from scratch or
  running a substantive upgrade, search and read 1–3 recent real pieces in the
  **exact target journal, format, and topic area**. Extract how they compress
  depth into tight space (opening hook, structural tension, institutional lever,
  counterargument handling, closing cadence).
- **Match official published typography**: Verify layout conventions directly
  against the journal website and published PDFs rather than guessing (e.g.,
  *NMI* Correspondence opens with `To the Editor —`; *NMI* Comment standfirsts
  use upright sans-serif rather than arbitrary italics).
- See [references/benchmark-patterns.md](./references/benchmark-patterns.md) for
  the verified benchmark library, *NMI* format limits, and proven title patterns.

## 2. Originality, Mechanism & Counterargument Bar

- **Reject "correct but generic" essays**: Never settle for surface calls to
  "improve transparency", "add audits", or "be more careful". Ask honestly
  whether an editor would desk-reject the draft for lacking novelty or echoing
  existing mechanisms (such as Registered Reports, DARPA milestones, or generic
  peer-review reforms).
- **Anchor on an era-specific generative-AI failure mode**: Move from symptom
  to mechanism — e.g., cost asymmetry between near-zero-cost AI flagging and
  weeks of human verification, incentive backlash that penalizes open labs, or
  the deadlock between freezing models for longitudinal studies and reviewers
  demanding the latest flagship model.
- **Converge on one memorable, actionable lever**: Prefer a single sharp,
  nameable institutional or technical mechanism (who does what, how it is
  checked, why voluntary goodwill fails) over a sprawling multi-actor wish list.
- **Pre-empt the strongest counterargument**: Explicitly answer the best
  objection (commercial secrecy, compliance/compute cost, efficiency loss, alert
  fatigue, or why findings from an older frozen model still generalize across
  model generations).

## 3. Title & Opening Discipline

- **Write thesis-forward titles**: Prefer bold, plain, direct titles that state
  the condition and prescription or take a clear stance (e.g.,
  *"When AI audits scale, journals need two-sided verification checks"*). Ban
  opaque metaphors (e.g., `both sides of the ledger`) and flat, non-committal
  questions.
- **Open on the core tension in sentence 1**: Cut throat-clearing and slow
  scene-setting. Do not spend 100+ words introducing theory or two separate
  anecdotes before revealing the argument.
- **Check opening example polarity**: Never open a critique with a positive
  exemplar (e.g., a well-resourced team that responded admirably and increased
  transparency) that accidentally undercuts a warning diagnosis. Lead with the
  systemic paradox or failure, and demote positive cases to ideal-case contrasts.

## 4. Macro-Structure, Paragraph Discipline & Closing

- **One paragraph, one unique job**: Assign every paragraph a single clear
  purpose and topic sentence. Adjacent paragraphs and sections must strictly
  **progress** or sit in clean **parallel** — never restate the same insight
  under a new heading or reuse the same hypothetical example across paragraphs.
- **Cut legacy draft detours ruthlessly**: Do not preserve off-topic subplots,
  redundant secondary cases, or niche rebuttals merely because they existed in
  an earlier draft (adjust unused references cleanly when cutting).
- **Ban literature-review name-dropping**: Never write `"A argues ..., B shows
  ..., as C has noted ..."`. Keep the author's own analytical claim as the
  grammatical subject and attach verified sources as clean superscripts.
- **Close with a sharp, thesis-anchored verdict**: End directly on the central
  claim with memorable force. **Never** introduce a new survey, interview
  anecdote, or unrelated metaphor in the final paragraphs.

## 5. Plain-English Depth & Lexical Precision

- **High depth, zero academic fog**: Aim for crisp, vivid, interdisciplinary
  *Nature* English that any scientist grasps on the first read without losing
  analytical rigor.
- **Eliminate invented jargon**: Replace heavy policy, economics, or philosophy
  buzzwords (e.g., `epistemic adjudication`, `temporal monoculture`,
  `perverse transparency penalty`) with plain, concrete phrasing.
- **Keep terminology era-accurate and unambiguous**:
  - Name **generative AI bulk paper screening** explicitly rather than vague
    `automated checks` when the argument hinges on modern generative AI tools.
  - Define unfamiliar organizations, tools, or concepts briefly at first mention
    (e.g., `the research-integrity startup Blacklight`, `public warning list`).
  - Verify causal connectors (`as soon as` vs `even if`), exact data-sharing
    labels (`table only` ≠ zero open data; avoid vague `closed AI`), and
    British/American English consistency (British English `en_GB` for *Nature*
    portfolio unless explicitly specified otherwise).
- See [references/jargon-and-precision.md](./references/jargon-and-precision.md)
  for the full replacement table and self-audit gates.

## 6. Minimalist Conceptual Figures (Fig. 1) & Source Hygiene

- **Prefer a 3-second schematic over a dense text table**: Replace 2–4 row
  wordy summary tables with a clean vector mechanism diagram (`Fig. 1`) that
  exposes causal loops, branching choices, or two-sided checks at a glance.
- **Cut figure text mercilessly**: Target ~50–100 words total inside the figure
  (≤6 words per node where practical). Avoid repeating prose sentences, avoid
  awkward mixed hierarchies (`a/b` stacked with `1/2`), and keep every label
  aligned 1:1 with main-text terms.
- **Externalize vector source code**: Always save TikZ/vector diagram code in a
  standalone file (e.g., `fig1.tex` or `figures/fig1.tex` via `\input{}`)
  rather than bloating `main.tex`.
- **When delegating sketches to GPT/Codex**: Write a tightly constrained prompt
  specifying logic flow, exact short labels, forbidden vague terms, and visual
  hierarchy, then inspect generated candidates critically before adopting.
- See [references/figure-and-overleaf.md](./references/figure-and-overleaf.md)
  for the full rubric and drawing prompt template.

## 7. Integrity, Co-Author Comments & Overleaf Execution

- **Zero fabrication**: Never invent empirical statistics, case details, quotes,
  or citations. Verify every new citation's authors, year, venue, title, and DOI
  against official publisher metadata before inserting.
- **Overleaf `Reviewing` discipline**: Always switch to `Reviewing` (`Edits
  become suggestions`) before the first edit, keep **all** edits as pending
  cards (`0 accepted / 0 rejected`), and use **minimal-span** edits for
  intra-sentence changes (replace a full sentence/block only during genuine
  structural rewrites).
- **Co-author comments**: Inspect every comment point by point, verify relevant
  facts/citations/skills thoroughly without shortcuts, apply minimal tracked
  edits, and reply directly to each thread.
- **Final verification**: Recompile twice (`0` Errors / `0` Warnings / `0`
  Overfull / `0` `??`), render **every** PDF page to PNG for visual inspection,
  and summarize substantive upgrades and open author decisions in the report.
