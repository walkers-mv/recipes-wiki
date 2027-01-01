# Recipes

What I actually cook. Each page is a real recipe with quantities and technique,
not a link. The table below is the whole collection at a glance.

| Recipe | Protein | Time | Effort | Tags | Last made |
|---|---|---|---|---|---|
| [Sheet-Pan Harissa Chicken Thighs, Chickpeas & Carrots](recipes/sheet-pan-harissa-chicken.md) | ~50 g | 40 min | easy | chicken · sheet-pan | 2026-10-12 |
| [Slow-Cooked Beef & Vegetable Stew](recipes/slow-cooked-beef-stew.md) | ~50 g | 2.5 hr | easy (hands-off) | beef · one-pot · makes extra | — |
| [Chicken Sausage (Seasoning Blend for 2 lb Ground Chicken)](recipes/chicken-sausage.md) | ~40 g | 35 min | easy | chicken · sausage · seasoning · batch | — |
| [Red Sauce with Roasted Fennel, Roasted Garlic & Chicken Sausage](recipes/red-sauce-chicken-sausage.md) | ~26 g | 90 min | medium | sauce · chicken · fennel · batch · freezer-friendly | — |
| [Chicken Parmesan with Creamy Vodka Sauce](recipes/chicken-parmesan-vodka-sauce.md) | ~52 g | 60 min | active | chicken · sauce · pasta · fried · italian | — |
| [Smoky Ancho–Chipotle Beef Chili](recipes/smoky-ancho-chipotle-beef-chili.md) | ~34 g | 2 hr | medium | beef · chili · one-pot · batch | — |
| [Brisket Rub — Whiskey Bent Pecanerry, Traeger Coffee Rub & Salt (by meat weight)](recipes/brisket-rub.md) | ~43 g | 5 min | easy | beef · seasoning · batch · rub | — |
| [Midnight Asada — Ancho-Coffee & Carne Asada Rub (by meat weight)](recipes/midnight-asada.md) | ~52 g | 45 min | medium | beef · rub · seasoning · grill | — |
| [Bananas Foster French Toast Casserole](recipes/bananas-foster-french-toast-casserole.md) | ~13 g | 75 min | medium | breakfast · casserole · overnight · make-ahead | — |
| [Shane's Thanksgiving Sausage & Bacon Stuffing](recipes/thanksgiving-sausage-bacon-stuffing.md) | ~16 g | 80 min | medium | pork · stuffing · side · thanksgiving · make-ahead | — |

## How this wiki works

- One page per recipe under `recipes/`, kebab-case filename.
- Add a row to the table above when you add a page. Frontmatter carries the
  machine-readable numbers; the table is the human view.
- Conventions and the frontmatter contract live in [SCHEMA](SCHEMA.md).
- Copy [`recipes/_TEMPLATE.md`](recipes/_TEMPLATE.md) to start a new page.

## Sources

Recipes come from wherever they come from — the weekly meal-plan blueprints,
cookbooks, the internet, family. The `source:` frontmatter field records which,
so a page borrowed from a blog can be re-checked without reading the whole thing.
Notes in `## Notes` are the accumulated "next time, do X" — they are the part
worth keeping, so don't prune them.
