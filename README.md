# Global Study Compass

Static site published at https://ones4u.github.io/global-study-compass/ (GitHub Pages, `main` branch `/docs`).

- `content/posts/*.md` — guides (UK/Canada/Australia/Germany student visa costs; UK Graduate Route, Canada PGWP, Australia 485 and Germany §20 compared)
- `content/pages/*.md` — about, contact, privacy, affiliate disclosure
- `site.json` — site metadata, base path `/global-study-compass`
- `docs/` — built output served by GitHub Pages

Build: `python3 ../_retire_study_shared/build.py .` (subpath-aware builder; prefixes every root-relative link with `/global-study-compass/`).

Figures checked 2026-12-21 against official sources listed in each guide.
