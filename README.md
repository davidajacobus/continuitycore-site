# continuitycore-site

Pre-launch teaser page for [ContinuityCore](https://github.com/davidajacobus/ContinuityCore) — a
self-hosted business continuity and organizational resilience platform.

This repo is deliberately separate from the product code repo (which is private) so the marketing
site can stay public regardless of how ContinuityCore's eventual licensing model shakes out.

Plain HTML/CSS, no build step, no JS dependencies. Preview locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Published via GitHub Pages from `main` at `https://davidajacobus.github.io/continuitycore-site/`.

Content ownership: `product-manager` (positioning/copy direction, drawing on the differentiators
in ContinuityCore's `requirements/market/competitive-landscape.md`) and `technical-writer`
(execution). Keep claims honest about what's actually built vs. planned, and don't imply
open-source/public-code access — the product repo is private and the licensing model isn't decided.
