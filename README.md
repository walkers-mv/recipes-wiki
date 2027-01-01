# Recipes

The family recipe collection — what actually gets cooked, with quantities,
technique, and the accumulated "next time, do X" notes.

**Read it here:** https://walkers-mv.github.io/recipes-wiki/

It is also served on the home LAN at `http://192.168.7.41:8088/recipes/`.

## What's in here

- `index.md` — the whole collection at a glance
- `recipes/<slug>.md` — one page per recipe
- `SCHEMA.md` — the conventions (frontmatter keys, how a page is laid out)

## Adding a recipe

Copy `recipes/_TEMPLATE.md` to `recipes/<kebab-case-slug>.md`, fill it in, and
add a row to the table in `index.md`. No config changes — the docs nav is
built from the folder. The site rebuilds on every push to `main`.

## How the docs render

GitHub Pages runs MkDocs with Material (`mkdocs.github.yml`) via
`.github/workflows/pages.yml`. The config is deliberately separate from the
home-lab one so the public site has no links to private home-lab pages.
