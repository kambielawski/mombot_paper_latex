# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a LaTeX manuscript for a paper titled "Robot Scientist" describing MOMbot — an autonomous robotic experimentation platform for synthetic developmental biology. The paper uses Nature citation style via biblatex/biber.

## Build Commands

```bash
# Full build (bibliography + document)
pdflatex main.tex && biber main && pdflatex main.tex && pdflatex main.tex

# Quick rebuild (no bibliography changes)
pdflatex main.tex
```

## Structure

- `main.tex` — Single-file manuscript (abstract, intro, results, discussion, methods)
- `bibliography.bib` — BibTeX entries managed via Zotero export
- `figures/` — Figure PNGs (fig1 through fig6), referenced as `figures/fig*.png`

## LaTeX Conventions

- Uses `biblatex` with `style=nature, backend=biber, sorting=none` — not traditional BibTeX
- Citations use `\cite{}`, bibliography printed with `\printbibliography`
- Author affiliations use `authblk` package with numbered superscripts
- Figures use `\includegraphics` with paths relative to project root (e.g., `figures/fig1_overview.png`)
- Biological species names are italicized with `\textit{}` (e.g., `\textit{Xenopus}`)

## Content Notes

- Several sections contain placeholder markers in angle brackets (e.g., `<explanations/references>`) or parenthetical TODOs indicating incomplete content
- The wet lab protocols subsections (Embryo Preparation, Organoid generation, Loose cell protocol) are stubs
- Discussion section is empty
- Some figure captions are minimal placeholders (fig4, fig5)
