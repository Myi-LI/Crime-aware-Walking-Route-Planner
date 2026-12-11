# Wandering Safely in NYC: Crime-Aware Walking Routes for Manhattan

**Live demo:** https://myi-li.github.io/Crime-aware-Walking-Route-Planner/

An interactive web app that lets pedestrians in Manhattan weigh walking distance against exposure to historically reported crime. Pick an origin and destination, a departure time and a maximum detour, and the app compares three routes side by side: the shortest path, an all-day exposure-aware route, and a time-adjusted route.

## How it works

- **Data:** NYPD Complaint Data Historic (NYC Open Data), 2021–2025, six offense categories, matched to 11,667 Manhattan street segments (OpenStreetMap via OSMnx).
- **Risk model:** Gamma–Poisson empirical Bayes smoothing of segment-level complaint rates, with time-of-week multipliers for eight departure windows and severity weights inspired by the Cambridge Crime Harm Index.
- **Routing:** Dijkstra's algorithm with a cost that trades distance against exposure, scanned over 16 trade-off values and filtered by a user-set detour cap (0–40%, default 20%).

Course project for Yale BIS 527 (Health Data Science), Fall 2026, team DatumDance.


## Results

Validated on held-out 2025 complaints (models trained on 2021–2024):

- Recommended routes passed **44–64% fewer** recorded complaints than the shortest path, at a mean detour of about **9%**.
- They beat the shortest path in **73–88%** of non-tied trips across 16 time × weighting settings (all p < 0.05).
- Real scores outperformed all 20 permutation placebos in every setting, so the gains come from spatial signal rather than from walking farther.

## Interpretation

Values are severity-weighted, annualized indices of historically *recorded* complaints. They are not the probability that a given trip leads to victimization, not neighborhood safety labels, and they do not adjust for pedestrian volume.

This repository is the project lead's copy and continues the app's development.

## Tools

Python (pandas, OSMnx, SciPy), JavaScript, Leaflet; built with AI coding agents (Claude Code with Opus / Sonnet / Haiku, ChatGPT).
