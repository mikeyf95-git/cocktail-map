# Cocktail Map

*Working title. The map of cocktails - learn one drink, unlock fifty.*

A cocktail library + calculator built around an interactive lineage/connections graph.
Full concept, decisions and research verdicts: [docs/PROJECT.md](docs/PROJECT.md).
The voice everything is written in: [docs/VOICE.md](docs/VOICE.md) - read this before
writing a single blurb. Data model: [docs/SCHEMA.md](docs/SCHEMA.md).

## Layout

```
data/raw/         source datasets as pulled (Bar Assistant MIT; IBA) - never edit
data/curated/     hand-curated source of truth: overrides, edges/, flavor.json, cocktails/
data/compiled/    the app's dataset: ingredients.json, cocktails.json, edges.json
docs/             PROJECT.md, VOICE.md, SCHEMA.md, CURATION.md
scripts/          normalize.mjs (raw + curated -> compiled), merge-flavor.mjs
web/              the Next.js app - `npm run dev` in web/ (port 3000)
```

The app has three views: **Library** (gallery grouped by spirit/family/era/glass),
**The Map** (interactive lineage graph, `?focus=<id>` to spotlight a drink), and
**My Bar** (what to pour from what you own, with substitution hints).

## Rebuild the dataset

```
node scripts/normalize.mjs              # preserves curated edges.json
node scripts/normalize.mjs --reset-edges  # also resets edges to the seed set
```

Current state: 613 cocktails (90 IBA, canon tier 1), 286 ingredients (roles seeded
for 259; flavour axes + intensity + sugar scored for the 119 core), 6 seed edges
(the Negroni family). Curation backlog: [docs/CURATION.md](docs/CURATION.md).

Rescore flavour axes: `node scripts/merge-flavor.mjs <scored-batch.json ...>` merges
and validates LLM-scored batches (see CURATION.md for the anchor-calibrated method).
