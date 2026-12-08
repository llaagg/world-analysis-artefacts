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

See the [article](../article.md) and [sources](../sources.md) for
interpretation and caveats.
