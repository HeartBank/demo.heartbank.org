# demo.heartbank.org

> ⚠️ **2026-11-11: these drawings are a dated record, not a source.** Once a surface is live, the live site is the record of what exists; no live site is generated from these files or checked against them any more (founder: *"deprecate all source drawings everywhere; keeping the demo in sync is unrealistic"*; `/build` Default 18). A redesign starts from the live code.

Review site for the `heartbank.org` landing: static artboards (English and Khmer, light plus one dark pass) and the page's motion explainer.

- These are **drawings. They charge nobody** and nothing here is live.
- Unlisted: hidden from search by named crawler in each page, no `robots.txt` (so link previews work).
- Khmer is our own and marked as a placeholder until a native reader approves it.
- Public repo: it holds drawings only. The spec and plan live in a private repo.
- Source of truth is this repo; the index and wall are generated from `canvas.json` (same scripts as `demo.heartbank.ceo`).
- Where a drawing and the memory files disagree, memory is canonical.

## The front page and the wall (2026-12-25)

They come from the template every demo site shares: `kit/` is a copy of `brand.333.eco/demo/`, never edited here. This site's own words, colors and groups are in `demo.json`. After any change: `node kit/shots.mjs`, then `python3 kit/check.py`. The drawings themselves are not touched by it: they are dated records.
