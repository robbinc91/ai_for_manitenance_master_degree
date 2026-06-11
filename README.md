# AI and Maintenance — Course Workbook

Introductory course workbook for a Master's-level course on **AI and Maintenance**. Designed for students who may not be specialists in either AI or maintenance engineering.

## Contents

| # | File | Topic |
|---|------|-------|
| — | `introduction.md` | Course overview, objectives, organisation |
| 1 | `chapter1-ai-fundamentals.md` | AI/ML/DL, supervised/unsupervised/reinforcement learning, neural networks, NLP, computer vision, ethics |
| 2 | `chapter2-predictive-maintenance.md` | Maintenance spectrum, sensors/IoT, feature engineering, RUL, case studies |
| 3 | `chapter3-ai-in-maintenance-operations.md` | Fault diagnosis, anomaly detection, root cause analysis, scheduling optimisation, digital twins |
| 4 | `chapter4-emerging-trends.md` | Explainable AI, transfer learning, edge AI, generative AI, autonomous robots |
| 5 | `chapter5-exercises.md` | 5 conceptual exercises + self-assessment checklist |

## Languages

The workbook is available in two languages:

- **English** — `en/`
- **Spanish** — `es/`

Each folder contains the same 6 files, translated.

## Audience

Master's students with varied backgrounds. The material focuses on concepts and intuition rather than heavy mathematics.

## Building PDFs

Requires the [md-to-pdf](https://www.npmjs.com/package/md-to-pdf) CLI (`npm install -g md-to-pdf`).

### Single chapter

```bash
md-to-pdf generate en/chapter1-ai-fundamentals.md -o chapter1.pdf
```

### Full workbook (merged)

Merge all chapters in order into a single PDF with a cover page:

```bash
# English
md-to-pdf merge \
  en/introduction.md \
  en/chapter1-ai-fundamentals.md \
  en/chapter2-predictive-maintenance.md \
  en/chapter3-ai-in-maintenance-operations.md \
  en/chapter4-emerging-trends.md \
  en/chapter5-exercises.md \
  -o workbook-en.pdf \
  --cover \
  --title "AI and Maintenance — Course Workbook" \
  --size A4

# Spanish
md-to-pdf merge \
  es/introduction.md \
  es/chapter1-ai-fundamentals.md \
  es/chapter2-predictive-maintenance.md \
  es/chapter3-ai-in-maintenance-operations.md \
  es/chapter4-emerging-trends.md \
  es/chapter5-exercises.md \
  -o workbook-es.pdf \
  --cover \
  --title "IA y Mantenimiento — Cuaderno de Trabajo" \
  --size A4
```

### Available templates

List templates with `md-to-pdf list-templates`. Apply one with `--template <id>`, for example:

```bash
md-to-pdf merge en/introduction.md en/chapter1-ai-fundamentals.md \
  -o sample.pdf --template moderna-minimalista
```

### Presentation PDFs

The presentation slides are in `en/presentation.md` and `es/presentation.md`, styled with `presentation.css` (A4 landscape).

```bash
# English presentation
md-to-pdf en/presentation.md \
  --stylesheet presentation.css \
  --launch-options '{ "args": ["--no-sandbox", "--disable-setuid-sandbox"] }' \
  --pdf-options '{ "path": "en/presentation.pdf", "format": "A4", "landscape": true, "printBackground": true }' \
  --page-media-type screen

# Spanish presentation
md-to-pdf es/presentation.md \
  --stylesheet presentation.css \
  --launch-options '{ "args": ["--no-sandbox", "--disable-setuid-sandbox"] }' \
  --pdf-options '{ "path": "es/presentation.pdf", "format": "A4", "landscape": true, "printBackground": true }' \
  --page-media-type screen
```

**Flags explained:**

| Flag | Purpose |
|------|---------|
| `--stylesheet presentation.css` | Applies the slide layout, colors, and typography |
| `--launch-options '... --no-sandbox ...'` | Required on Ubuntu 23.10+ where AppArmor blocks Chrome's sandbox |
| `--pdf-options '... printBackground: true ...'` | Ensures background colors and gradients render |
| `--page-media-type screen` | Uses screen media queries so styled backgrounds appear |
