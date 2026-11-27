# Testing and results

## What was tested

1. **Code check:** the prototype's JavaScript was checked with `node --check` (no syntax errors).
2. **Scoring tests:** the app's own `score()` function and species data were run in Node.js for five plot scenarios. Results below are the real output.
3. **Manual click-through:** every screen was opened in a browser (desktop and phone width): plot input → analysis → matches → species detail → planting map → share plan.
4. **Deployment:** the live site at https://vatsaltrivedi-code.github.io/root-access/ was opened and loads correctly.

## Scoring results

| Sunlight | Watering | Top 4 matches | Flagged "avoid" (score < 50%) |
|---|---|---|---|
| 7 h | Rain only | Khejri 96%, Rohida 92%, Desi Babool 90%, Ber 87% | Arjun, Gulmohar, Ashoka |
| 7 h | Daily | Khejri 96%, Neem 93%, Rohida 92%, Desi Babool 90% | none |
| 4 h | Rain only | Khejri 78%, Rohida 74%, Desi Babool 72%, Neem 63% | Arjun, Ashoka, Gulmohar |
| 3 h | Weekly | Neem 84%, Khejri 69%, Rohida 65%, Desi Babool 63% | Ashoka, Arjun, Gulmohar |
| 10 h | Rain only | Khejri 96%, Rohida 92%, Desi Babool 90%, Ber 87% | Arjun, Gulmohar, Ashoka |


## What the results show

- On a hot, sunny plot with **rain-only** watering (typical for Jaipur), native drought-tolerant trees (Khejri, Rohida, Desi Babool, Ber) rank highest, and water-hungry trees (Arjun, Gulmohar, Ashoka) are flagged to avoid.
- When **daily watering** is possible, Neem moves up and nothing is flagged.
- On **shady** plots, sun-loving species lose points and the more shade-tolerant Neem ranks first.

These match what forest-department guidance says about species choice in semi-arid Rajasthan.

## Limitations

- Scores come from a simple rule-based formula, not from a trained or validated model.
- Rainfall (~600 mm/yr) and soil ("Sandy loam") shown in the app are sample values; live data is not connected yet.
- The dataset has 8 species. Recommendations have not yet been checked against our campus survey data.
