# Personal Website (MkDocs + Material)

This repo hosts my personal site built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). It’s structured for quick iteration using the `uv` toolchain.

## Getting Started
1. Install dependencies:
   ```bash
   uv sync
   ```
2. Launch the live preview:
   ```bash
   uv run mkdocs serve
   ```
   The dev server reloads automatically as you edit files under `docs/`.

## Project Layout
- `mkdocs.yml` – site configuration (theme, navigation, plugins).
- `docs/index.md` – homepage template with personal details.
- `docs/publications.md` – publication list in Markdown.
- `docs/blog/` – blog landing page plus individual posts.
- `my_publications.bib` – source BibTeX used for the publications page.
