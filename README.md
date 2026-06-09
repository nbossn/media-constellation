# Media Constellation

Interactive visualization of the FIC (Frame-Inversion Classifier) 89-day media dataset.
Each point is a story, positioned by Emotional Resonance (ER) × Epistemic Value (EV) score.

**Live:** https://nbossn.github.io/media-constellation/

## What this shows

- **Blue dots** — stories covered primarily by the left cluster
- **Amber dots** — stories covered primarily by the right cluster
- **Green dots** — center/international coverage only
- **Purple stars** — bilateral blind spots: stories absent from BOTH US partisan clusters
- **Size** = coverage depth (number of sources)
- **Opacity** = relative recency within the arc

The visualization currently shows **mock data**. To load real Arc 30 data:

1. Clone the [news-bias project](https://github.com/nbossn) (after branches are merged)
2. Activate the venv: `source .venv/bin/activate`
3. Run: `python media_constellation_export.py`
4. Copy `data/constellation.json` to this repo's `data/` folder
5. Commit and push — the visualization auto-switches to real data on reload

## Presets

- **Iran 35-Hour Blackout** — highlights the strongest bilateral SBS finding in the corpus
- **Bilateral Events Only** — shows all stories absent from both US partisan clusters
- **Show All Stories** — resets all filters

## Background

Part of Nick Boss's ongoing media bias research using the Filter-Immune Coverage (FIC) framework.
Paper in preparation, 2026.
