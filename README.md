# Root Access

Match a plot's sunlight, rainfall and soil to native, drought-tolerant trees, then map where to plant them — so fewer saplings die. Built first for semi-arid Jaipur (~600 mm rain a year, mostly in the monsoon).

Supports SDG 15 (Life on Land): planting only helps if the trees survive.

## Prototype

`index.html` is a clickable, single-file prototype (Desert Dawn design). Open it in any browser, or turn on GitHub Pages for this repo.

Flow:
1. **Describe the plot** — location, daily sunlight, how much watering is possible.
2. **Plot report** — conditions and ranked species matches; trees to avoid.
3. **Species detail** — why it fits, key traits.
4. **Planting map** — tap spots to see what goes where; share the plan.

> **Sample data only.** Match scores come from a simple rule-based formula in the page (sun hours, watering, native or not). They are not validated. Rainfall and soil values are placeholders.

## Planned data sources

- Weather and rainfall: Open-Meteo, CHIRPS
- Soil: SoilGrids
- Native species: forest department guidance
- User input: plot location, photo, sunlight hours
- Validation: campus survey of gardeners' species choices and plot checks
