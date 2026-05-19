# bse-brand

[![Render examples](https://github.com/estebandegetau/bse-brand/actions/workflows/render.yml/badge.svg)](https://github.com/estebandegetau/bse-brand/actions/workflows/render.yml)

A [Quarto brand](https://quarto.org/docs/authoring/brand.html) for the
**Barcelona School of Economics** — clean, minimal, patently BSE.

## What you get

- `_brand.yml` — single source of truth for color, type, and logo
- `logo/` — square mark and horizontal wordmark, in light and dark variants
- `examples/` — sample article, slide deck, and Typst report

## Design tokens

| Token             | Value     | Role                                   |
|-------------------|-----------|----------------------------------------|
| `bse-teal`        | `#00829B` | Primary — headings accent, links       |
| `bse-teal-deep`   | `#005F72` | Hover, depth                           |
| `bse-teal-soft`   | `#3FB8CD` | Info, dark-mode accent                 |
| `bse-coral`       | `#E94E2B` | Danger, emphasis                       |
| `bse-amber`       | `#E0A100` | Warning                                |
| `bse-leaf`        | `#3A8E4A` | Success                                |
| `bse-ink`         | `#0F1417` | Body text on light                     |
| `bse-stone`       | `#6B7780` | Muted text                             |
| `bse-mist`        | `#F5F7F8` | Soft surface                           |
| `bse-paper`       | `#FFFFFF` | Page background                        |

Typography: **Inter** for body and headings, **JetBrains Mono** for code —
both pulled from Google Fonts.

## Using the brand in another project

Drop the contents of this repository alongside your Quarto project, or vendor
it as a submodule, then point your project at the brand file:

```yaml
# _quarto.yml
brand: path/to/bse-brand/_brand.yml
```

Quarto resolves the relative `logo/` paths from the brand file's location, so
keep `_brand.yml` and `logo/` together.

## Render the examples

```bash
cd examples
quarto render article.qmd     # HTML
quarto render slides.qmd      # Revealjs
quarto render report.qmd      # Typst PDF
```

Output lands in `examples/_output/`.

## Light + dark

`_brand.yml` defines a shared palette and per-mode overrides under `light:`
and `dark:`. HTML respects the user's mode toggle; slides and PDF use the
light defaults.

## Logo assets

The included SVGs are clean type-based marks built from the brand color and
Inter. Replace them with the official BSE logo files when available — keep
the same filenames and the rest of the brand stays untouched.
