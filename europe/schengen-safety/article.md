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

The composite score uses Eurostat data only. OECD safety indicators are reported alongside it as reference columns (see below) but do not affect the score or the ranks, because the OECD database has no data for Cyprus, Malta or Liechtenstein and including it would make countries incomparable. The EU Agency for Fundamental Rights' violence-against-women survey was considered during the analysis but is not included in the score or result table.

## OECD reference indicators

The result table also includes three indicators from the OECD "How's Life?" database, which underlies the Better Life Index safety dimension: the homicide rate (deaths per 100,000 inhabitants, from health statistics, so it differs from police-recorded homicide), and the share of people aged 15 and over who do not feel safe walking alone at night, for everyone and for women (2025). Cyprus and Malta have no OECD data.

- Women are less likely than the average person to feel safe at night in every country covered, by roughly 2 to 13 percentage points.
- The northern countries with the highest recorded sexual-violence rates (Sweden, Denmark, Norway, Finland, Iceland) have comparatively low shares of people not feeling safe at night. This is consistent with the caveat above that high recorded rates partly reflect reporting and recording practices.
- The highest shares of women not feeling safe at night are in Greece (49%), Bulgaria (37%), Romania (36%), Belgium (36%) and Slovakia (35%); the lowest are in Switzerland and Norway (13–14%).

## Sources

Data were retrieved on **2026-12-07**. The result table uses the latest available observation per country and indicator.

1. **Eurostat, Police-recorded offences by offence category** (`crim_off_cat`), rates per 100,000 inhabitants. Categories: intentional homicide, rape, sexual assault, robbery, and burglary of private residential premises. [Dataset](https://ec.europa.eu/eurostat/databrowser/view/crim_off_cat/default/table) · [API](https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/crim_off_cat)
2. **Eurostat, Crime, violence or vandalism in the area** (`ilc_mddw03`), EU Statistics on Income and Living Conditions (EU-SILC). Percentage of households with dependent children (`hhcomp=DCH`), total population irrespective of poverty-risk status (`rskpovth=TOTAL`). [Dataset](https://ec.europa.eu/eurostat/databrowser/view/ilc_mddw03/default/table) · [API](https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/ilc_mddw03)
3. **OECD, How's Life? database, Safety domain** (`DSD_HSL@DF_HSL_CWB`, version 1.1): homicides (deaths per 100,000 inhabitants) and not feeling safe at night (% aged 15+; Gallup World Poll), total and women. Reference columns only; not part of the score. [Better Life Index safety topic](https://www.oecdbetterlifeindex.org/topics/safety/) · [API](https://sdmx.oecd.org/public/rest/data/OECD.WISE.WDP,DSD_HSL@DF_HSL_CWB,1.1/all)

For additional source metadata and the full result-table description, see
[sources.md](https://github.com/llaagg/world-analysis-artefacts/blob/main/europe/schengen-safety/sources.md)
and
[results/README.md](https://github.com/llaagg/world-analysis-artefacts/blob/main/europe/schengen-safety/results/README.md).
