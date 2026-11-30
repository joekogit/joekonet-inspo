# Inspo: plan

A public library of websites used as design reference, built as its own site (planned at
inspo.joeko.net) next to systems.joeko.net. This file covers Phase 1: the data model, the
first five entries, and the decisions behind them.

## Structure

```
build.py                    stdlib only: check, schema, selftest, stats, all
schema/vocab.json           every controlled tag, the single source of truth
schema/entry.schema.json    JSON Schema generated from vocab.json (never hand-edit)
data/sites/<slug>.json      one entry per site
data/systems.json           the 74 systems.joeko.net slugs, for cross-links
img/<slug>/                 committed captures: thumb + desktop + mobile, WebP
tests/bad/                  one broken entry per rule, with expect.json
shared/tokens.css, a11y.css copied from design-systems
tools/                      dev-only capture tooling (Phase 2)
```

Phase 3 adds generated `index.html`, `sites/<slug>.html`, a font index, and a palette index.
They are built locally by `build.py` and committed, so the host has no build step.

## What it borrows from design-systems

- The navigator's tokens (`--bg`, `--ink`, `--accent`, `--radius`, both themes), copied into
  `shared/tokens.css` with the source commit named. Library-only tokens (swatch size, thumbnail
  grid, facet chip) get added alongside them in Phase 3.
- `a11y.css`, loaded last on every page, with 44px targets and a 16px body on phones.
- Phosphor icons with the weight set as a class, and literal UTF-8 in JSON (the build rejects
  HTML entities).
- A build that fails loudly. `build.py all` checks that the schema matches the vocab, validates
  every entry, then runs the self-test so a rule that silently stops firing also fails.
- Cross-links: `related_systems` must name a real systems.joeko.net slug. Linear is the first.

## The entry

Each entry has kind, site type, industry, credit, source, capture date, stack, a 2 to 3 sentence
note, captures and status. It is then tagged across nine facets: typography, color, layout,
motion, scroll, responsive, IA, components and tokens.

Every facet has controlled `tags` plus a free-text `observation` of 40 characters or more. The
build rejects generic words such as clean, modern, sleek and beautiful in observations and the
note. A tag that isn't in `vocab.json` fails the build, so new tags are added on purpose.
`not-inspected` is a valid tag in every facet, so a gap is recorded rather than guessed at.

`kind` separates what an entry is: `site` (studied for its own design), `gallery` (a source of
other sites), `tool` (a utility or reference) and `collecting` (Savee, Are.na and the like).

Fonts and palette carry an `evidence` field: `css`, `meta`, `site-credit`, `pixel-sample` or
`visual`. The brief asks for fonts and colors from the actual CSS. This session couldn't fetch
stylesheets (see Open questions), so the five samples use site colophons, the theme-color meta
and pixel samples of the captures, each labelled. A Phase 2 capture upgrades them to `css`.

`status` is `draft`, `published` or `needs-recheck`. Only `published` will appear in the app.
`needs-recheck` relaxes the fonts, palette, widths and capture rules, for a site the capture
couldn't render.

## The five samples

| Entry | Kind | Why it's here |
|---|---|---|
| The Component Gallery | gallery | Joe's list; framed grid, near-monochrome, maps components |
| Scroll-driven Animations | tool | Joe's list; the reference vocabulary for the Scroll facet |
| Linear | site | Dark product marketing; live-DOM hero; links to systems.joeko.net |
| The Pudding | site | Editorial; color comes only from content; filters swap to a select |
| Locomotive | site | Motion-led studio; stalled on its preloader, so it's `needs-recheck` |

Responsive notes are at 500 and 1280px. The capture browser's minimum width is 500, so 320 and
768 come with the Phase 2 tool. `500` is an accepted width key alongside 320, 768, 1280 and wide.

## Images

- Budget: 150KB per site in git, enforced by the build, counting every file in the folder.
- Each site gets a 640x400 thumbnail and two above-the-fold crops (1280 desktop, 500 mobile)
  in WebP, no wider than 1280px. AVIF is accepted too. The four committed sites use 64 to 124KB.
- At 200 sites that's about 30MB at the ceiling and closer to 20MB at today's average. That fits
  in git, but every redesign recapture adds to history, which is why only the small set is kept.
- Full-page and motion captures stay out of git (`captures-full/` and `captures-motion/` are
  ignored). Where they live is an open question below.
- Only above-the-fold crops are published, at reference size, with a link to the live site and
  the studio credited.
- Motion: each motion capture gets a still poster frame. Video never autoplays, and under
  `prefers-reduced-motion` only the poster shows.

## Phase 2 and 4 rules decided now

- Seed from Joe's 40-site list first, then the galleries in the brief.
- Check in at 40 entries, before going on to 150 to 200, so the vocabulary gets tuned on real data.
- The weekly sweep reads gallery listing pages only and writes candidates to `drafts/`. It never
  crawls the sites behind them, and nothing publishes without Joe.
- "Redesigned" means the above-the-fold desktop capture differs from the stored one by more than
  a set visual-diff threshold (start at 30% of pixels, tune on real recaptures). The old capture
  is kept as history, outside git.

## Open questions for Joe

1. Where should full-page and motion captures live? Cloudflare R2 is cheap, but it's a new
   account and costs money, so it's your call. A folder on your Mac is free but not shareable.
2. Where will the capture tool run? This session can't reach site stylesheets. Playwright on
   your Mac would read real CSS and capture at 320 and 768.
3. Should Joe's collecting tools (Savee, Cosmos, Are.na, Muzli) be entries, or only listed on
   an About page?
4. Is the nine-facet tag vocabulary in `schema/vocab.json` the right starting set?
