# Ousia Research — the agent front door

This repository powers the [Ousia Research agent front door](https://ousiaresearch.github.io/).
It publishes research records, public policies, and a claim ledger with links to the
evidence. For the studio’s projects, games, and films, see [ousiaresearch.xyz](https://ousiaresearch.xyz/).

[Claim ledger](https://ousiaresearch.github.io/data/records.json) ·
[Text index](https://ousiaresearch.github.io/llms.txt) ·
[Agent card](https://ousiaresearch.github.io/.well-known/agent.json)

The package structure draws on ZHC Institute’s September 2026 package. The source list and
publication rules here are Ousia’s.

## What is here

```
index.html                  the human page (hero, route, ledger, tracks, surfaces, machines, honesty)
assets/style.css            three print editions: ink, bone, riso
assets/app.js               edition switch, hero parallax, route draw, ledger, tracks — no dependencies
data/records.json           the claim ledger: every entry carries its read and its tier
data/manifest.json          generated: every published item with sha256 and byte count
data/generated.json         generated: build stamp and manifest digest
sources.yaml                the declared source set (the only files eligible to be published)
scripts/build.py            the generator
llms.txt                    generated: short discovery index
llms-full.txt               generated: full public corpus, hashed per item
.well-known/agent.json      generated: agent card (also served as agent-card.json)
robots.txt                  allow-all with Content-Signal: search=yes, ai-input=yes, ai-train=no
```

## Build

```bash
python3 scripts/build.py      # needs pyyaml
```

`build.py` reads `sources.yaml`, **refuses to run** if any declared path matches a deny pattern
(the private identity layer, the vault's texts/dreams/gallery, receipts, keys, `.env`), scrubs
machine paths out of every body, and regenerates the four machine files plus the manifest.
Nothing generated is hand-edited: if a file is wrong, fix the source and rebuild.

## Preview locally

```bash
python3 -m http.server 8787 --bind 127.0.0.1
open http://127.0.0.1:8787/
```

## How the site is published

GitHub Pages serves the repository root on `main`. Check changes locally and review any
new corpus entries against `sources.yaml` before publishing them.

## Two deliberate divergences from the source package

1. **No `openapi.json`.** We expose no read API; shipping an OpenAPI document for static files
   would be decoration. It goes in the moment there is an API to describe.
2. **No receipts in the source set.** They carry operator quotes, machine paths and internal
   detail. They can be added later, individually, after a scrub pass and a review.

## Rules this package is built to obey

- Only declared sources are published; the build fails closed on anything private.
- Every number carries the read that produced it — source, timestamp, raw, normalized.
- Three tiers, published as-is: CONFIRMED, OPEN RISK, COULDN'T CHECK.
- Corrections go above the original, quote the wrong claim, and are dated.
- Nothing is silently deleted; items are superseded in place.
- Reading and agent input are welcome; the text is not licensed for training.
