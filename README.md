# PhD Research Handbook — Protein Engineering & Biosensors

A digital scientific book built with [Quarto Books](https://quarto.org/docs/books/), documenting concepts, methods and literature for doctoral research on protein engineering and genetically encoded fluorescent biosensors.

This handbook is intended for **non-confidential scientific education**. It must not contain unpublished laboratory results, internal protocols or confidential sequences.

## Requirements

- [Quarto](https://quarto.org) (developed with 1.11.9)
- Python 3 with `jupyter`, `nbformat` and `ipykernel` (see `requirements.txt`)
- R is optional and currently **not executed** (see the Conventions appendix)

## Rendering

From the project root:

```bash
quarto render          # build the full book into _book/
quarto preview         # live preview in the browser while editing
```

Code results are cached in `_freeze/` (`freeze: auto`) and recomputed only when a document's source changes.

## Structure

| Path | Content |
|---|---|
| `_quarto.yml` | Book configuration; **every chapter must be registered here**. |
| `index.qmd` | Preface. |
| `01-…` to `08-…` | The eight parts. Each folder has an `index.qmd` overview plus narrative chapters. |
| `concepts/` | Concept Library: one `.qmd` per concept (`#sec-concept-<id>`). |
| `papers/` | Paper Notes: one `.qmd` per article, named `<citekey>.qmd` (`#sec-paper-<citekey>`). |
| `appendix-conventions.qmd` | Claim tags, naming, cross-references, bibliography and code conventions. |
| `references.bib` | BibTeX bibliography (Zotero + Better BibTeX auto-export). |
| `references.qmd` | Generated bibliography page. |
| `nature.csl` | *Nature* citation style (CSL project, CC BY-SA 3.0). |
| `templates/` | Paper triage, deep paper analysis, concept and methodology templates (not rendered). |
| `figures/` | Figures used in the book. |
| `scripts/` | Reusable Python (and, later, R) code imported by chapters. |
| `notebooks/` | Exploratory notebooks (not rendered). |
| `data/` | Small, non-confidential datasets only. |

## Claim tags

`[EVIDENCE]`, `[INTERPRETATION]`, `[HYPOTHESIS]`, `[MY-INFERENCE]`, `[UNVERIFIED]` — defined in the Conventions appendix.

## Adding content

1. Copy the appropriate template from `templates/` to its destination folder.
2. Replace the placeholders and set the chapter identifier.
3. Register the file in `_quarto.yml` under the correct part.
4. Run `quarto render` and check for warnings (unresolved cross-references or citations).
