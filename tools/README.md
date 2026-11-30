# tools/

Dev-only. Nothing here is needed to serve the site, and nothing it installs is committed.

Planned for Phase 2:

- `capture.py`: Playwright (Chromium with GPU) on a machine with open network access. For a URL it
  saves a 1280x800 and a 500x900 above-the-fold shot, a full-page shot to `captures-full/`, reads
  `getComputedStyle` for every visible text node to list font families, and samples background and
  text colors from the DOM. Output is a draft entry with `evidence: "css"` that Joe reviews.
- `optimize.py`: turns captures into the committed WebP/AVIF set and refuses to write if the site
  folder would pass 150KB.
- `sweep.py`: reads gallery listing pages only, never the sites behind them, and writes candidates to
  `drafts/` for review.
