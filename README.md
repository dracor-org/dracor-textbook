# DraCor Textbook

[![DOI](https://zenodo.org/badge/github/1045628020.svg)](https://doi.org/10.5281/zenodo.24711687)

The DraCor Textbook is a curated, pedagogically structured Open Educational Resource (OER) developed developed as part of the [DraCorOS](https://oscars-project.eu/projects/dracoros-fostering-open-science-digital-humanities-connecting-dracor-ecosystem-eosc) project. It complements (rather than replaces) the community-driven DraCor Notebooks by offering a coherent learning path for working with the Programmable Corpora of DraCor.

The Textbook is published as a Jupyter Book website (GitHub Pages) and is under active development.

## Scope and Audience

This Textbook is designed for:

- MA students in the Humanities with little or no Digital Humanities background
- Self-study learners and classroom teaching contexts
- Learners with no prior programming experience

## Repository Structure

The book source lives in `docs/`:

- `docs/` — Jupyter Book source (markdown files / notebooks, `_config.yml`, `_toc.yml`, images, etc.)
- `docs/_static/` — static assets (logo, favicon, etc.)
- `docs/images/` — images used in chapters (recommended: per-chapter subfolders)
- `docs/references.bib` — shared bibliography (BibTeX)
- `binder/` — Binder configuration (optional)

## Build Locally

Prerequisites:

- Python 3.12 (as in the CI build and `.binder/runtime.txt`)
- `pip`

Install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Build the book with: 

```
jupyter-book clean docs --all
jupyter-book build docs --all
```

## Licence

This work is licensed under CC BY 4.0. To view a copy of this licence, visit:
[https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/).

## Suggested Citation

Rojas Castro, Antonio; Börner, Ingo; Beine, Julia Jennifer; Skorinkin, Daniil; Trilcke, Peer; Fischer, Frank (eds.) 2026. *DraCor Textbook*. [https://github.com/dracor-org/dracor-textbook](https://github.com/dracor-org/dracor-textbook). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

[Author]: [Chapter Title]. In Rojas Castro, Antonio; Börner, Ingo; Beine, Julia Jennifer; Skorinkin, Daniil; Trilcke, Peer; Fischer, Frank (eds.) 2026. *DraCor Textbook*. [https://github.com/dracor-org/dracor-textbook](https://github.com/dracor-org/dracor-textbook). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
