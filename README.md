# Poople Word Graph

A word graph visualization for [poople.io](https://poople.io) — the daily word-ladder game where every puzzle ends at POOP.

Every 4-letter English word that can reach POOP (4,931 of them), connected by one-letter swaps (28,467 links), laid out as a planetary system: POOP is the sun, and each orbit is one more step away.

**[▶ Open the live map](https://williambudi.github.io/poople-word-graph/)**

## Features

- Hover any word to see its shortest route(s) to POOP; click to lock it
- Expedition mode: fly the camera along a route, hop by hop
- Search any 4-letter word
- Edge thickness = route traffic (how many shortest paths use that link)
- Analytics panel: step distribution, top hubs, busiest links, per-word inspector
- Light / dark themes

## How it's built

Word list from Webster's (via `english-words`), BFS from POOP to assign each word its step-distance, shortest-path counting for route multiplicity and edge flow. Rendered as a single self-contained HTML file with D3 force layout on canvas.

Longest route in the dictionary: 11 steps.
