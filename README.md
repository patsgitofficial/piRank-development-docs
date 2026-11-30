# PiRank Development Docs

Technical documentation and API reports for the **PiRank** SEO platform — built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

**Live site:** https://patsgitofficial.github.io/piRank-development-docs/

## Contents

- **Brand** — Brand module API reference, test results & optimization report
- **Research** — Keywords, Competitors, and Rankings module APIs, API testing, and improvements

## Local development

```bash
python -m venv .venv-docs
source .venv-docs/bin/activate
pip install -r requirements.txt

mkdocs serve   # live preview at http://127.0.0.1:8000
mkdocs build   # build static site into site/
```

## Deployment

Pushing to `main` triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which builds the site and publishes it to the `gh-pages` branch via `mkdocs gh-deploy`. Enable GitHub Pages on that branch under **Settings → Pages**.
