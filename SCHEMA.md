# Recipes wiki — conventions

The contract for this vault. Keep it short enough that it actually gets followed.

## Layout

| Path | What goes here |
|---|---|
| `index.md` | the master table of every recipe (hand-maintained) + how-this-works |
| `recipes/<slug>.md` | one page per recipe, kebab-case slug |
| `recipes/_TEMPLATE.md` | copy-to-start template (hidden from the site nav) |
| `SCHEMA.md` | this file (hidden from the site nav) |

This is a **public git repo** (`walkers-mv/recipes-wiki`). Edits are committed and
pushed automatically every 15 minutes by `wiki-git-sync@recipes.timer`. It is served
read-only at `/recipes/` on the wiki router (`:8088`, LAN + tailnet, no auth) and on
GitHub Pages at https://walkers-mv.github.io/recipes-wiki/ (built by
`.github/workflows/pages.yml` using `mkdocs.github.yml` — a separate config with no
links to the private home-lab wikis).

## Frontmatter contract

Every recipe page starts with this block. Keys are lowercase snake_case; MkDocs
strips the block from the rendered page, so it is invisible on the site.

```yaml
---
title: Sheet-Pan Harissa Chicken Thighs, Chickpeas & Carrots
serves: 2
protein_g: 50
time_min: 40
effort: easy
tags: [chicken, sheet-pan, weeknight]
source: week of 2026-10-12 meal plan
last_made: 2026-10-12
---
```

| Key | Required | Notes |
|---|---|---|
| `title` | yes | human title, free text |
| `serves` | yes | number; quantities in the body must match it |
| `protein_g` | yes | grams per serving — the reason this wiki exists is meal planning |
| `time_min` | yes | total wall-clock minutes, not active minutes |
| `effort` | yes | exactly one of `easy`, `medium`, `active` (see below) |
| `tags` | yes | list; reuse existing tags before inventing one |
| `source` | yes | where it came from; `original` if you made it up |
| `last_made` | no | date, or omit/`—` if never |

`effort` means how much *attention* it costs, which is what actually decides whether
a dish gets cooked on a weeknight:

- `easy` — one pan/pot, or a hands-off oven/braise
- `medium` — two components in parallel
- `active` — a sear-plus-pan-sauce build, or anything needing a timer and a stir

## Body contract

```markdown
## Ingredients

**Meat**

- quantities on every line, grouped the way you shop (Produce / Dairy / Pantry)
  when the list is long; inline is fine when it's short
- note the blank line after every group label — see Rule 6

**Pantry**

- mark pantry staples "if low" / "if out"

## Method
1. numbered, 3–6 steps, **real temps and times** (425°F, 22–25 min)
2. name the technique (sear, roast, broil, simmer) — "cook until done" is not a step

## Notes
- what to do differently next time
- how it scales, and what it makes extra (backup servings)
- which other recipes here share its ingredients (use [[wikilinks]])
```

Optionally `## Variations` after Notes.

## Rules

1. **Never paste a wall of prose.** A recipe that doesn't get read doesn't get cooked.
2. **Numbers are the point.** Temps, times, grams, quantities — every line.
3. **Cross-link deliberately.** The meal plan reuses ingredients across nights; `[[wikilinks]]`
   between pages are how that overlap stays visible. The `roamlinks` plugin renders them.
4. **`## Notes` is append-only.** It's a log of what you learned, not a spec.
5. **Adding a recipe = new page + a row in `index.md`.** Two edits, no config changes:
   `mkdocs.yml` has no explicit `nav`, so new pages appear on their own.
6. **Always put a blank line between a group label and its list.** `**Meat**` immediately
   followed by `- item` renders as *run-on prose*, not bullets: Python-Markdown will not start
   a list that interrupts a paragraph. It fails **silently** — no build warning, no failed
   link, no 404, so a link-checker can't see it. Every ingredient group in this vault was
   broken this way until someone read the rendered HTML. Copy `_TEMPLATE.md` (blank lines
   baked in), and if a page looks wrong, check the raw HTML for `- ` inside a `<p>` rather
   than trusting the source markdown. This applies to *any* bold label introducing a list.
