# Inspo

A public library of websites used as design reference, tagged across typography, color, layout,
motion, scroll, responsive behaviour, information architecture, components and tokens. It's a
sibling to [systems.joeko.net](https://systems.joeko.net) and shares its tokens and accessibility
rules.

Phase 1 is the data model and five sample entries. See [PLAN.md](PLAN.md).

## Working on it

```
python3 build.py all        # schema drift check, validate entries, self-test, stats
python3 build.py check      # validate data/sites/*.json only
python3 build.py schema     # regenerate schema/entry.schema.json after editing vocab.json
```

It needs Python 3 and nothing else. To add a tag, add it to `schema/vocab.json` and run
`python3 build.py schema`. The build fails on any tag that isn't there.

## Attribution and scope

Unlike systems.joeko.net, which reproduces no brand material, this library shows real
screenshots of real sites, because studying them is the point. To keep that fair:

- Captures are reference-sized, above-the-fold crops only, with no full-page copies published.
- Every entry links to the live site and credits the studio or designer where one is known.
- Notes describe what each site does, so they can be read by the people who made it.

If you made one of these sites and want it changed or removed, open an issue.

Not affiliated with any site shown.
