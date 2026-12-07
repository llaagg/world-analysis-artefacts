---
layout: article
title: Safety for families in the Schengen area
description: A comparison of recorded crime and perceived neighbourhood safety across 28 countries, with a focus on families with children.
region: Europe
date: 2026-12-07
permalink: /europe/schengen-safety/
---

This comparison brings together police-recorded crime and perceived neighbourhood safety across 28 countries in the Schengen-area comparison, including Cyprus, a candidate for Schengen accession. It focuses on measures relevant to families with children and women's personal safety.

The ranking puts Poland, Slovakia, and Czechia at the lower end of the composite insecurity score, while Sweden, France, and Belgium are at the higher end. These are relative results within this comparison, not a prediction of any individual's risk or a definitive judgement of how safe a country is to live in.

## What the ranking shows

The score combines five police-recorded crime rates with the share of households with dependent children reporting crime, violence, or vandalism as a problem in their local area. Crime rates are per 100,000 inhabitants.

| Rank | Country | Composite insecurity score |
| ---: | :--- | ---: |
| 1 | Poland | 0.0594 |
| 2 | Slovakia | 0.0915 |
| 3 | Czechia | 0.1222 |
| 26 | Belgium | 0.6148 |
| 27 | France | 0.6692 |
| 28 | Sweden | 0.6703 |

The complete ranking, including the underlying indicator values, is available as the [publication-ready result table](results/safety-ranking.csv).

## How to interpret the results

The composite min-max normalises each indicator across countries with data, weights homicide, rape, and sexual assault at 1.5 each, and gives robbery, residential burglary, and the household perception measure a weight of 1 each. Lower scores mean lower measured insecurity relative to the other countries in this table.

Italy is not ranked because its reported sexual-violence category does not separate rape and sexual assault in this dataset. Liechtenstein is not ranked because the household-survey indicator is unavailable. Eurostat's latest available year is used separately for each country and indicator, so reference years vary. Legal definitions, crime reporting, and recording practices also differ between countries; higher recorded rates do not necessarily imply higher underlying incidence.

This published ranking uses Eurostat data only. The OECD Better Life Index safety dimension and the EU Agency for Fundamental Rights' violence-against-women survey were considered during the analysis but are not included in the score or result table.

## Sources

Data were retrieved on **2026-12-07**. The result table uses the latest available observation per country and indicator.

1. **Eurostat, Police-recorded offences by offence category** (`crim_off_cat`), rates per 100,000 inhabitants. Categories: intentional homicide, rape, sexual assault, robbery, and burglary of private residential premises. [Dataset](https://ec.europa.eu/eurostat/databrowser/view/crim_off_cat/default/table) · [API](https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/crim_off_cat)
2. **Eurostat, Crime, violence or vandalism in the area** (`ilc_mddw03`), EU Statistics on Income and Living Conditions (EU-SILC). Percentage of households with dependent children (`hhcomp=DCH`), total population irrespective of poverty-risk status (`rskpovth=TOTAL`). [Dataset](https://ec.europa.eu/eurostat/databrowser/view/ilc_mddw03/default/table) · [API](https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/ilc_mddw03)

For additional source metadata and the full result-table description, see
[sources.md](https://github.com/llaagg/world-analysis-artefacts/blob/main/europe/schengen-safety/sources.md)
and
[results/README.md](https://github.com/llaagg/world-analysis-artefacts/blob/main/europe/schengen-safety/results/README.md).
