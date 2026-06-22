---
name: westlake-paper-slides
description: "Generate Westlake University beamer slides for paper talks or rebuttals by combining the beamertheme-westlake workflow with a concise paper-slides structure. Use when the user asks for 西湖大学 beamer, Westlake slides, 用西湖 beamer 做论文介绍, or a Westlake-themed rebuttal deck that keeps the branded title page and default section pages."
argument-hint: [paper-dir-or-output-dir]
---

# Westlake Paper Slides

Build a Westlake-themed beamer deck for: **$ARGUMENTS**

This is a specialized variant of `paper-slides`: the deck should look like a Westlake talk first, then optimize the slide outline around that style.

## Defaults

- Theme source: `https://github.com/myhsia/beamertheme-westlake`
- Output format: beamer LaTeX plus compiled PDF
- Default ratio: `16:9`
- Default engine: `pdflatex`; switch to `xelatex` for CJK text
- Preferred structure: title, section dividers, content slides, conclusion, optional rebuttal section
- Visual priority: preserve the Westlake title page, default section divider pages, and figure-led slides

## Non-Negotiables

- Keep the branded first page. Never delete the first slide just to remove overlap or "simplify" the deck.
- If the title page overlaps, fix spacing, box width, font size, or line breaks while preserving the Westlake look.
- Use plain `\section{}` so the theme's default divider pages appear naturally.
- Do not add a custom TOC or directory slide unless the user explicitly asks for one.
- If an overview slide is requested, keep it simple and textual; do not replace the theme's divider behavior.
- Prefer the actual paper figure for the method slide. If the user points to a specific asset, use that asset.
- Do not expose provenance tags such as `[manuscript]`, `[server-verified]`, or `[local-curated]` on slides.
- If a final rebuttal PDF exists, treat it as canonical over markdown drafts.

## Inputs To Confirm

Gather these before drafting:

- paper title, authors, affiliations, and venue/year
- paper source directory and figure directory
- deck type: intro talk, full talk, or rebuttal extension
- any user-specified hero figure or method figure
- final rebuttal PDF path, if rebuttal slides are requested

## Theme Setup

Vendor or copy the Westlake theme into the deck workspace so the build is self-contained. Prefer the bundled theme assets shipped with this skill before fetching anything from the network.

Recommended layout:

```text
deck/
  main.tex
  beamerthemewestlake.sty
  theme/
    media/
  assets/
```

Bundled files in this skill:

```text
theme/
  beamerthemewestlake.sty
  media/
    westlake-badge-cn.pdf
    westlake-badge-en.pdf
    westlake-logo.pdf
    westlake-paint-a.png
    westlake-paint-b.png
  upstream/
    beamertheme-westlake.dtx
    beamertheme-westlake.ins
templates/starter/
  main.tex
  latexmkrc
```

For an out-of-the-box deck, copy these into the deck directory:

```bash
cp -R /path/to/westlake-paper-slides/templates/starter/. deck/
cp /path/to/westlake-paper-slides/theme/beamerthemewestlake.sty deck/
mkdir -p deck/theme
cp -R /path/to/westlake-paper-slides/theme/media deck/theme/
```

Use the theme directly in the preamble:

```latex
\graphicspath{{assets/}{theme/media/}}
\usetheme[
  logobg = westlake-logo.pdf,
  lbadge = westlake-badge-en.pdf,
  mainbg = westlake-paint-a.png,
  basebg = westlake-paint-b.png
]{westlake}
```

Use a custom title frame only when needed to resolve overlap. That frame should still show the Westlake badge and background and visually match the theme.

## Content Workflow

1. Inspect the paper and extract a short talk narrative.
2. Build sections with `\section{}` instead of manual divider slides.
3. Keep one message per slide.
4. Prefer figures over dense bullets.
5. Use short presentation language, not paper prose.

## Group Meeting Technical Deck Rules

For group meetings, monthly academic updates, and method-transfer talks, optimize for technical clarity rather than broad motivation. These decks are for teachers and students who need to understand what was implemented, what was tested, and what the evidence supports.

- Use declarative slide titles. Do not use question titles or titles ending in `?` / `？`.
- Keep information density high. Every content slide should contain one of: a mechanism diagram, an implementation-level method mapping, an equation with definitions, a result table, or an experimental decision criterion.
- Avoid low-signal status language such as "current status", "readout", "what happened", "we previously got wrong", "debug", "runner", "watcher", "tmux", "host", "GPU", and similar process narration.
- Prefer rigorous academic labels: `机制解析`, `方法对应关系`, `实验结果分析`, `实验设计与判别标准`, `证据边界`, `训练目标`, `输入输出`, `符号定义`.
- When presenting another method, explain its modules by `input/output`, `training signal`, and `role in the pipeline`, not by repository class names.
- When comparing with local code, show the mechanism-level correspondence. Do not display file paths, function names, class names, or config keys on slides unless the user explicitly asks for a code walkthrough.
- If code-level details are important for traceability, keep them in speaker notes, source comments, or the final response, not in the rendered slide body.
- Do not include internal process corrections, checkpoint confusion narratives, or debugging history unless the user explicitly asks for a lab-internal postmortem.

## Formula And Symbol Rules

Any slide with formulas must be self-contained enough for an audience that has not read the code.

- Define every symbol appearing in a formula on the same slide whenever space permits.
- Use compact two-column symbol tables when definitions are numerous.
- Define dimensions and indices, not only variables. Examples: `B` batch size, `N` token count, `C` channel dimension, `K` selected layer count, `L` total layer count, `i` aggregation index.
- Define operators and constants. Examples: `Norm`, `mean_tokens`, `||.||_2`, `I`, `epsilon`, `lambda`.
- Keep formulas visually central and definitions visually subordinate; the formula should remain readable from the back of a seminar room.
- If a formula becomes crowded, split the slide into `数学形式` and `符号定义 / 机制差异` rather than shrinking the text excessively.

## Mechanism Slide Rules

For architecture or model-transfer slides:

- Start with a visual pipeline of the model modules.
- For each module, include input/output and training signal rather than implementation class names.
- If explaining a paper such as RAEv2, separate encoder-side mechanisms from generation-side mechanisms. Do not imply that all components transfer directly to the target task.
- For layer aggregation, state whether the weights are fixed, averaged, summed, normalized, or learned. Distinguish a paper's implementation from the local adaptation.
- Use terms like `fixed average`, `simple-add`, `learnable linear combination`, and `scale normalization` only when their mathematical meaning is clear on the slide.
- For negative or bounded results, phrase the interpretation as an empirical observation and preserve the evidence boundary.

## Academic Tone Pass

Before compiling, run a dedicated tone pass to remove generic AI style and internal lab-operational wording. This is mandatory for group meetings, paper talks, rebuttal talks, and monthly academic updates.

Prompt pattern to apply slide-by-slide:

```text
Rewrite this slide for a formal academic audience.

Keep all technical claims, numbers, and evidence boundaries unchanged.
Remove AI-sounding polish, generic encouragement, internal debugging language, and operational shorthand.
Prefer precise academic terms: observation, evidence boundary, diagnostic finding, controlled ablation, evaluation protocol, ongoing experiment, completed run.
Avoid: internal, debug, failed, do not overclaim, cheap probe, pending, done, running, readout, low-signal status labels, AI-style value phrases, vague takeaways, and unexplained abbreviations.
Use concise slide language: one message per slide, direct claim before details, concrete evidence before interpretation.
If the result is negative, phrase it as a bounded empirical observation rather than a failure narrative.
```

Checklist:

- Replace internal status labels with academic states: `completed`, `ongoing`, `not yet evaluated`, `awaiting downstream evaluation`.
- Replace failure framing with diagnostic framing: `checkpoint confound`, `negative control`, `evidence boundary`, `supported conclusion`.
- Expand shorthand when space permits: `diversity` instead of `div`; `no-DG evaluation` instead of `nodg`.
- Keep method names and metric names exact, but remove raw provenance tags from rendered slides.
- Replace informal result labels such as `读数` with academic labels such as `实验结果分析`, `验证结果`, or `结果解释`.
- Check that rendered slide titles are declarative statements, not questions.
- Check that formulas have symbol definitions and that technical slides do not expose class names, function names, file paths, config keys, or repository-specific labels unless requested.
- Avoid decorative or generic AI phrasing; each slide should state a concrete claim, result, or next decision.

Default slide families:

- title
- introduction or motivation
- method overview
- results or case study
- conclusion
- rebuttal, if requested

## Method Slide Rule

The method page should use the real method figure from the paper whenever possible.

- If the figure is already PDF, PNG, or JPG, include it directly.
- If the figure is EPS, convert it before inclusion.
- Keep the method slide mostly visual; avoid re-drawing the diagram unless the source asset is unusable.

Typical EPS conversion:

```bash
epstopdf main5.eps --outfile=paper_method.pdf
```

## Rebuttal Workflow

Only enter this path if the user asks for rebuttal slides.

1. Prefer the final rebuttal PDF as the source of truth.
2. Extract reviewer questions and the final response, reviewer by reviewer.
3. Build concise `concern -> final response` slides.
4. Add a simple rebuttal overview slide only when helpful or explicitly requested.
5. Keep claims faithful to the final rebuttal; do not pull incomplete wording from abandoned drafts.
6. Use final polished language, not raw manuscript tags or drafting annotations.

A good rebuttal section usually looks like:

- `\section{REBUTTAL}`
- optional overview slide
- one to two slides per reviewer, depending on density
- a closing slide only if there is a clear synthesis message

## Quality Bar

Before finishing, compile and visually inspect the deck.

Compile:

```bash
latexmk -pdf main.tex
```

Use `xelatex` when the deck contains Chinese text.

Check these pages explicitly:

- title slide: no overlap, badge placement intact
- first slide after each `\section{}`: default theme divider looks correct
- method figure slide: no clipping and readable scale
- result tables: no overflow
- rebuttal overview and reviewer slides: no draft markers and no crowded bullets

If the deck is meant to be shared outside LaTeX, export to PPTX only after the PDF version is stable.

## Output Expectations

Deliver at least:

- `main.tex`
- local theme and assets needed to rebuild
- `main.pdf`

When useful, also leave:

- converted method figure assets
- a small `assets/` directory with copied figures used by the deck

## Decision Rules

When choices are ambiguous, prefer:

1. Westlake theme fidelity over generic beamer simplification
2. default section divider pages over custom TOC slides
3. real paper figures over re-drawn approximations
4. final rebuttal PDF over draft notes
5. concise talk-ready wording over manuscript-style completeness
