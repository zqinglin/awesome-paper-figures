---
name: paper-figure-design
description: Design, draw, or critique publication figures for research papers and surveys. Use for framework diagrams, method comparisons, visual explanations, timelines, taxonomies, and scientific illustrations, especially when matching reference figures or preparing editable artwork for a manuscript.
---

# Paper Figure Design

Start with the scientific relationship the reader should see. Build an original figure around it. Keep the reader's path through the figure shorter than the corresponding explanation in prose.

Use the requested mode. For critique, inspect the supplied figure and prioritize concrete repairs. For a reference search or design discussion, stop at the requested stage. For production, follow the four stages below. Work through one figure at a time unless the user requests otherwise.

## 1. Research and references

Read the relevant manuscript section, caption, neighboring figures, and author notes. Write one sentence stating the takeaway. Record what must stay fixed, what changes, and what would be misleading to imply. Verify unfamiliar mechanisms in primary sources before drawing arrows.

Determine the target page width, height available after the caption, output format, language, and editing requirements. Use the manuscript template when available. State assumptions if it is missing.

Start with the author's approved examples, then search [Awesome Paper Figures](https://github.com/zqinglin/awesome-paper-figures#figure-index), [Paper Gallery](https://longhz140516.github.io/PaperGallery/), and relevant original papers. Look across fields for the same visual problem. Inspect actual figures at comparable widths. If retrieval fails, distinguish unseen references from those inspected.

**Choice 1 — References.** In a collaborative workflow, show a numbered visual shortlist with paper links, figure numbers when known, and one transferable detail each. Use permitted previews or link to the source. Let the user mix layout, illustration, and color preferences. Preserve prior selections and rejections. Skip this choice when the direction is clear or the user delegates it.

## 2. Figure design

Read [design.md](references/design.md). Map each scientific relationship to a visual device. Decide what the reader should see first, what they should compare, and which details the caption can carry.

**Choice 2 — Composition.** When the direction is open, propose two or three genuinely different compositions. For each, explain the reading order, the hard technical detail, the reference feature being adapted, and the cost in page space. Recommend one. Respect a request to discuss before drawing. If the user approved a plan or requested autonomous work, proceed without another approval round.

## 3. Drawing and refinement

Read [illustration.md](references/illustration.md) before making assets. Use the user's preferred authoring tool. Keep labels, equations, connectors, and technical components editable wherever the target permits. Group by scientific function. Keep the sources of custom artwork.

Build a complete first composition early. Render it, inspect the actual image, and compare it with the chosen references. Use [evaluation.md](references/evaluation.md) for each revision. Fix scientific errors and reading order before polishing artwork, spacing, and typography. Rebuild a weak composition even if it already took considerable effort.

Honor explicit iteration budgets. Spend the time on meaningful alternatives, technical verification, artwork, and print proofs. Parameter sweeps can expose layout defects. Repeated renders, elapsed time, and automated scores alone do not demonstrate improvement. Keep a brief record of the problem, change, and observed result. Show previews at material milestones during long work.

## 4. Review and delivery

Check the final export in the manuscript at its intended size. Reopen editable files and verify that artwork, text, symbols, and groups survive. For multiple languages, review each layout separately. Report any check that could not be performed.

Show the finished image inline when supported. Supply the requested editable source, publication export, preview, caption, and relevant asset credits. Include a page proof when the manuscript is available. Identify any raster layers in a PDF or slide. Keep the original manuscript intact unless integration was requested.

## Optional project preferences

Apply only the settings the user adopts. An example for a bilingual survey follows. This is a brief for the agent, not a configuration file that requires a parser.

```yaml
language: English first
bilingual: true
independent_layouts: true
authoring: PowerPoint
editable: true
illustration: hand-drawn pencil accents
references: [KABB, G-Memory]
layout: {background: white, width_mm: 170, target_aspect_ratio: 2.1}
typography: Times New Roman with suitable CJK fonts
workflow: {collaborative: true, one_figure_at_a_time: true, minimum_minutes: 120}
publication_proof: true
```
