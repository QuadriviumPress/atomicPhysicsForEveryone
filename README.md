# Atomic Physics for Everyone

This repository contains a MyST Markdown edition of *Atomic Physics for
Everyone: An Introduction to Atomic Physics, Quantum Mechanics, and Precision
Spectroscopy with No College-Level Prerequisites* by Will Raven. The MyST
book is the primary edition maintained here: its configuration, chapters,
appendices, and figure assets all live at the repository root.

The original book was published by Springer in 2025 and is available as an
open-access work at
[doi:10.1007/978-3-031-69507-0](https://doi.org/10.1007/978-3-031-69507-0).
This rendition preserves the book's prose, equations, figures, worked
examples, problems, and chapter structure in an accessible web-native format.

## Read and edit the MyST edition

The main entry points are:

- [`myst.yml`](myst.yml) — project metadata and table of contents
- [`index.md`](index.md) — book landing page
- [`chapters/`](chapters/) — the converted chapters and appendices
- [`images/`](images/) — EPUB-derived chapter figures

## Build

```bash
npm install
npm run start          # preview
npm run verify         # structural and conversion checks
npm run build          # static site in _build/html/
npm run check          # verify and build
```

CI runs on pull requests (`.github/workflows/ci.yml`); pushes to `main`
deploy via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

## Live site

https://quadriviumpress.com/atomicPhysicsForEveryone/

## License

© The Author(s) 2025. The original book and this MyST edition are licensed
under the [Creative Commons Attribution 4.0 International License
(CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Source conversion

See [Bindery’s conversion guide and Python helpers](https://github.com/QuadriviumPress/bindery/tree/main/skills/quadrivium-book-to-myst) for EPUB extraction, PDF rendering, cropping and LaTeX splitting.

## Individual chapter PDFs

With the full PDF in `exports/` (from `npm run build:pdf` or the Exports
artifact), run the following in a Python virtual environment before building
the site.

```sh
python3 -m pip install PyMuPDF==1.26.7 PyYAML==6.0.3
npm run build:chapters
npm run build
```

Each chapter keeps the book's printed page numbers and includes its attribution
page. Pages deployment runs the extraction automatically when a compatible
book PDF is available.
