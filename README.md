# Root Access

**Native tree recommendation system.** Root Access matches a plot's sunlight, water and soil conditions to native, drought-tolerant trees, then shows where to plant them, so fewer saplings die.

- **Live prototype:** https://vatsaltrivedi-code.github.io/root-access/
- **Project reel (103 s):** https://drive.google.com/file/d/1qnsAn0zR8XGoAVzMUY_f4LgwT0W7COZK/view?usp=sharing
- **Course:** Technology and Sustainability [2026CSAE102], Bennett University
- **SDG:** 15, Life on Land

---

## 1. Problem identification

Saplings planted across Indian cities, campuses and housing societies often die because species are picked without checking soil, shade, water or heat. Plantation drives usually report saplings *planted*, not saplings that *survived*.

Jaipur is semi-arid, with roughly 600 mm of rain a year, mostly in the monsoon. Unsuitable species there fail quickly or need heavy watering. Native trees like Khejri suit these conditions, yet choices are often made by habit.

**Who is affected:** campus and society gardeners, municipal nurseries, residents and planting volunteers (lost time, money and effort); neighbourhoods that miss out on shade and cooler streets; scarce water, soil and local wildlife.

**If unaddressed:** saplings keep dying, water and money are wasted, cities stay hotter, and public trust in greening drives falls.

## 2. Planning

Full proposal: [`docs/Milestone1_Proposal.pdf`](docs/Milestone1_Proposal.pdf)
Business Model Canvas: [`docs/RootAccess_BMC.pdf`](docs/RootAccess_BMC.pdf)

Approach: use location-based data (GIS) because tree survival depends on location. Combine a plot's shade, rainfall and soil, compare them with each species' needs, and show the result as a planting map.

Faculty feedback we acted on: the solution must be practical for gardeners and planting teams, consider soil, shade, rainfall and water availability, and present results on an easy-to-read map.

## 3. Design

Design document (architecture + UI): [`docs/RootAccess_Design.pdf`](docs/RootAccess_Design.pdf)

![Architecture](design/architecture.png)

We explored three UI directions and chose **A · Desert Dawn** for its friendly, readable style suited to gardeners:

| A · Desert Dawn (chosen) | B · Night Canopy | C · Field Notebook |
|---|---|---|
| ![A](design/screens/A-desert-dawn-chosen.png) | ![B](design/screens/B-night-canopy.png) | ![C](design/screens/C-field-notebook.png) |

## 4. Development and implementation

**Technology:** HTML, CSS and JavaScript (single page, no backend). Hosted on GitHub Pages.

| Module | Status | Where |
|---|---|---|
| Plot input (location, sunlight, watering) | Working | `index.html` |
| Native species dataset (8 species) | Working | `data/species.json`, `index.html` |
| Suitability scoring and ranking | Working (rule-based) | `score()` in `index.html` |
| Species detail | Working | `index.html` |
| Planting map + share plan | Working | `index.html` |
| Rainfall / temperature data (Open-Meteo, CHIRPS) | Planned | — |
| Soil data (SoilGrids) | Planned | — |
| GIS mapping of real plots | Planned | — |

**Field evidence:** photos and a short clip from our nursery and plantation-area visits are in [`evidence/`](evidence/). They show saplings in planted beds, dried-out nursery plants and empty pots where saplings did not survive.

## 5. Testing and results

See [`docs/TESTING.md`](docs/TESTING.md). In short: with rain-only watering in full sun, the app ranks Khejri, Rohida, Desi Babool and Ber highest and flags Arjun, Gulmohar and Ashoka as poor fits. Results change sensibly when watering or sunlight changes.

> **Note:** scores come from a simple rule-based formula and are not yet validated. Rainfall and soil values shown in the app are sample data.

## 6. Conclusion

The prototype shows that a simple, location-aware matching step can steer gardeners towards native, drought-tolerant trees and away from water-hungry ones. This supports SDG 15: planting only helps if the trees survive.

## 7. Future work

- Connect live rainfall and temperature (Open-Meteo, CHIRPS) and soil data (SoilGrids)
- GIS map with real plot boundaries and shade layers
- Estimate shade from a photo of the plot
- Grow the species database using forest-department guidance
- Validate recommendations against our campus survey and track sapling survival at 3, 6 and 12 months

## Repository structure

```
index.html            Clickable prototype
data/species.json     Native species dataset
design/               Architecture diagram and UI design screens
docs/                 Milestone 1 proposal, BMC, design document, testing report
evidence/             Field photos and clip
```
