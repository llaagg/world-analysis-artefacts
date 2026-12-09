# Schengen family-safety results

`safety-ranking.csv` lists 23 countries from lowest to highest composite
insecurity score. It includes the underlying Eurostat rates for homicide,
rape, sexual assault, robbery, residential burglary, and households with
dependent children reporting local crime, violence, or vandalism as a
problem, plus the reference year of every value. Crime indicators are the
latest observation in 2024–2025. The household indicator is the 2023
EU-SILC value because no 2024 or 2025 observation has been published. The
score is a weighted mean of min-max-normalised indicators. The OECD columns
are reference indicators only and are blank when no 2024–2025 observation
exists.

`excluded.csv` lists countries left out of the ranking and the required
indicators missing from the 2024–2025 window.

`timeseries.csv` lists every source year for each country and indicator.
A `missing` status means that year is on the source time axis but has no
value. `used_in_current_ranking` marks the cell selected for
`safety-ranking.csv`.

`three-step-ranking.csv` splits the single composite score above into
three separately min-max-normalised indicators, grouping only the source
indicators that share a data-collection methodology, instead of blending
all six into one number:

- **Step 1 — Common Group** (`step1_common_group_*`): homicide, robbery,
  burglary. Same Eurostat `crim_off_cat`/ICCS source; the most
  cross-nationally comparable legal categories.
- **Step 2 — Rape + sexual assault** (`step2_rape_sexual_assault_*`): same
  source, but the least legally-comparable categories — consent-based vs.
  force-based definitions and incident-counting rules differ by country
  and change over time (e.g. Sweden 2018, Poland 2025). Read as recorded
  reporting intensity, not a directly comparable incidence ranking.
- **Step 3 — Perception** (`step3_perception_*`): the EU-SILC household
  crime/violence/vandalism measure, a survey-based perception indicator
  that is methodologically unrelated to the police-recorded indicators in
  Steps 1–2.

Each step's rank and score (0 = safest/best, 1 = least safe/worst) is
independent — a country's scores are not meant to be summed across steps.
Produced by `scripts/three_step_ranking.py` from the same `results.csv`
snapshot as `safety-ranking.csv`.

See the [article](../article.md) and [sources](../sources.md) for
interpretation and caveats.
