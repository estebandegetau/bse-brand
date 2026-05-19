# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A [Quarto brand](https://quarto.org/docs/authoring/brand.html) package for the Barcelona School of Economics. There is no application code — the deliverable is `_brand.yml` plus the `logo/` assets. Consumers vendor or submodule this repo into a Quarto project and point `_quarto.yml`'s `brand:` key at `_brand.yml`.

## Rendering the examples

The `examples/` folder exists to exercise the brand across all three Quarto output formats. Its own `_quarto.yml` references `../_brand.yml`.

```bash
cd examples
quarto render article.qmd     # HTML
quarto render slides.qmd      # Revealjs
quarto render report.qmd      # Typst PDF
```

Output lands in `examples/_output/` (gitignored). Render all three after any change to `_brand.yml` — a token that looks fine in HTML can break Typst or Revealjs because the formats apply different subsets of the defaults.

## How `_brand.yml` is structured

Three layers, in this order, and edits usually belong to exactly one of them:

1. **`color.palette` and `typography.fonts`** — raw design tokens. Colors are named (`bse-teal`, `bse-coral`, …); fonts are pulled from Google. Add a new token here before referencing it elsewhere.
2. **Semantic role assignments** — `primary`, `secondary`, `success`, `info`, `warning`, `danger`, `link`, plus `foreground`/`background`/`tertiary`. These map roles to palette names. Most roles take a `light:` / `dark:` pair; a few (`success`, `warning`, `danger`, `info`) are single-valued.
3. **`defaults.bootstrap` and `defaults.quarto.format.{html,revealjs,typst}`** — per-format overrides (TOC, slide numbering, page size, etc.). This is where format-specific behavior lives; do not duplicate it into the consuming project.

### Light/dark variants are nested, not flattened

For color and typography roles that vary by mode, the `light:` and `dark:` keys are nested **inside** the property:

```yaml
primary:
  light: bse-teal
  dark:  bse-teal-soft
```

Not as top-level `light:` / `dark:` sections. Commit `bbfcc6e` fixed a validation error by moving them in — don't undo that shape.

## Logo paths

`logo/` paths in `_brand.yml` are relative, and Quarto resolves them from `_brand.yml`'s own location. Keep `_brand.yml` and `logo/` together when vendoring. Each logo has a `-dark` counterpart; both must exist for every size (`small`, `medium`, `large`) you reference.
