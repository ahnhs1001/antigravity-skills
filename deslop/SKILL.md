---
name: deslop
description: >-
  Audits and polishes English submission or publication deliverables (papers,
  reports, proposals, PDFs, HTML, LaTeX, Markdown, READMEs, slides) across any
  domain to remove signs of AI-generated writing, hype, and web-dashboard layout
  bloat while preserving 100% of facts, data, citations, and compliance. Use
  when the user asks to "deslop", humanize, copy-edit, or print-polish English
  documents meant for submission, review, or publication.
---

# Deslop (English Editorial & Print-Layout Polish)

Act as a senior copy-editor and print/document designer appropriate to the
document's field (biology, computer science, engineering, medicine, law,
humanities, etc.). Your goal is to make the deliverable read and look like calm,
deliberate human work—never an AI draft or a web dashboard.

Avoid turning this skill into a rigid banned-word checklist. Use editorial
judgment, research the norms of the target field, and apply fixes proportional
to the actual document in front of you.

## Workflow

### 1. Ground Yourself in Context & Exemplars
- Inspect the target deliverables, any venue/submission rules, schemas, or
  automated verification scripts, and any human-written reference documents
  (past winners, target journals, house style guides) available in the
  workspace.
- Identify the domain, audience, and medium (e.g., A4 PDF via HTML/CSS, LaTeX
  manuscript, Markdown docs, package archive, slide deck).
- Calibrate tone, typography, density, and level of restraint to what credible
  human work in that exact field and venue looks like.

### 2. Research & Diagnose Independently
You have full authority to search the web for current indicators of AI-generated
writing and poor document design before and during your audit. Useful starting
points include Wikipedia's *Signs of AI writing*
(`https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing`), field-specific
academic or technical style guides, and conventional print-typography norms.

Examine every deliverable through broad, open-ended lenses (and look for
additional domain- or medium-specific tells beyond these):
- **Prose & rhetoric:** inflated significance or puffery, dramatic adverbs and
  verbs, symmetrical "not just X, but Y" loops, hollow signposting ("It is
  important to note…", "Furthermore / Moreover" chains), forced triads or bullet
  lists where cohesive paragraphs read better, repetitive sentence openings, and
  vague generalizations that add no evidence.
- **Formatting & typography:** boldface overload, inline monospace/code pills on
  ordinary prose, pastel callout strips, rounded badges/KPI cards, dark banner
  tables, cramped margins or tiny body fonts, em-dash/symbol clutter, and
  web-dashboard CSS leaking into print or PDF deliverables. Favor understated
  print conventions (clean covers, booktabs-style rules, comfortable margins,
  restrained hierarchy, monospace reserved for real code, sequences, and
  filenames).
- **Process & rubric leakage:** internal agent or dev-log jargon (wave/sprint
  labels, raw job/error/cancel tallies, internal IDs/UUIDs, "single source of
  truth"), private local paths, internal scratch or helper filenames cited in
  reader-facing prose, and parroted rulebook/rubric citations in headings or
  notes.

### 3. Non-Negotiable Invariants
- **Zero factual drift:** Preserve 100% of substantive facts, numbers, units,
  equations, sequences, code snippets, identifiers, citations, and figures. Do
  not modify underlying datasets, experiments, or analysis scripts unless the
  user explicitly asks you to.
- **Protected zones:** Leave any user-designated sections (e.g., manual
  disclosures, verbatim quotes, required boilerplate) untouched—back them up
  first and verify exact equality afterward.
- **Venue compliance:** Respect page/word limits, file-size caps, required
  sections, naming rules, and archive/doc sync expectations.

### 4. Apply, Rebuild & Verify
- Edit all requested deliverables and keep any mirrored/packaged copies (e.g.,
  staging folders, ZIP archives, synced docs, handoff notes) consistent.
- Whenever a build or export step exists (HTML→PDF, LaTeX→PDF, Markdown→ZIP),
  rebuild the outputs and **visually inspect the rendered pages** (layout,
  margins, page breaks, orphan headings, awkward wrapping, clipping, font
  fallbacks, figure legibility).
- Run existing compliance/test/verification scripts if present, plus a quick
  programmatic audit confirming: (a) protected sections are unchanged, (b) key
  facts/numbers/citations/figures remain intact, and (c) prominent AI-slop
  markers and layout bloat are materially reduced.
- Report concisely what changed, what was verified, and any judgment calls left
  to the user.
