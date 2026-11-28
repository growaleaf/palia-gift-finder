# Palia Villager Gift Finder

Static page. Search an item (Pinecone, Silk Thread, etc.) to see which villagers love or like it. Or pick a villager to see their full loved and liked gift lists.

## Data

Parsed from `../source_ggrecon.html` (ggrecon.com, "Palia: Best Villager Gifts" guide, fetched 2026-11-27) via `../parse.py` into `../parsed.json`, then embedded in `data.js`.

23 villagers covered by the source, all 23 parsed. Two "liked" cells could not be split into individual item names because the source's `<li>` markup runs two adjacent item names together with no separator (e.g. Auni's liked list contains the literal source text "Garden Leafhopper Common Field Cricket", and Kenyatta's contains "Creamy Carrot Soup Brushtail Dragonfly"). Rather than guess where to cut these, the parser kept the source text verbatim and flagged both in `parsed.json`'s `anomalies` list. Nothing else is invented; villagers or gifts not in the source are simply not listed. Weekly wants rotate and are not covered by this source, so they are not included here either.

## Files

- `index.html` — the page
- `data.js` — the 23 villagers' loved/liked gift data (also usable from Node via `module.exports`)
- `test.js` — known-answer tests, run with `node test.js`

## Caveat

Single source, loved and liked gifts only, no weekly wants. Community gift guides can disagree with each other and with in-game behavior. Verify in-game.
