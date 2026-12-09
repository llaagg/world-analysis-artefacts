---
layout: article
title: Safety for families in the Schengen area
description: A comparison of recorded crime and perceived neighbourhood safety for families with children, ranking 23 countries with complete 2024–2025 data.
region: Europe
date: 2026-12-08
permalink: /europe/schengen-safety/
---

This comparison brings together police-recorded crime and perceived neighbourhood safety for Schengen-area countries and Cyprus, a candidate for accession. It focuses on measures relevant to families with children and women's personal safety. Twenty-three countries have every required indicator in the publication window and are ranked; seven do not and are listed separately.

The ranking puts Poland, Slovakia, and Czechia at the lower end of the composite insecurity score, while Sweden, France, and Belgium are at the higher end. These are relative results within this comparison, not a prediction of any individual's risk or a definitive judgement of how safe a country is to live in.

## What the ranking shows

The score combines five police-recorded crime rates with the share of households with dependent children reporting crime, violence, or vandalism as a problem in their local area. Crime rates are per 100,000 inhabitants.

| Rank | Country | Composite insecurity score |
| ---: | :--- | ---: |
| 1 | Poland | 0.0594 |
| 2 | Slovakia | 0.0915 |
| 3 | Czechia | 0.1222 |
| 21 | Belgium | 0.6148 |
| 22 | France | 0.6692 |
| 23 | Sweden | 0.6703 |

The complete ranking, including the underlying indicator values and their reference years, is available as the [publication-ready result table](results/safety-ranking.csv). Countries omitted because a required indicator is missing are in [excluded.csv](results/excluded.csv). Every source year, including gaps, is in [timeseries.csv](results/timeseries.csv).

## How to interpret the results

The composite min-max normalises each indicator across countries with data, weights homicide, rape, and sexual assault at 1.5 each, and gives robbery, residential burglary, and the household perception measure a weight of 1 each. Lower scores mean lower measured insecurity relative to the other countries in this table.

The ranking uses the latest police-recorded crime observation inside 2024–2025. The household measure remains the 2023 EU-SILC value because Eurostat has not published a 2024 or 2025 observation for that series. Cyprus, Hungary, Iceland, Italy, Liechtenstein, Luxembourg, and Norway are not ranked because at least one required indicator is missing in that window. The year-by-year file shows which earlier years those countries do have. Legal definitions, crime reporting, and recording practices also differ between countries; a higher recorded rate does not by itself prove a higher underlying incidence.

The composite score uses Eurostat data only. OECD safety indicators are reported alongside it as reference columns (see below) but do not affect the score or the ranks. The EU Agency for Fundamental Rights' violence-against-women survey was considered during the analysis but is not included in the score or result table.

## A three-step alternative: separating indicators by methodology

The single composite score above blends indicators with very different
cross-country comparability into one number. As an alternative read,
[`results/three-step-ranking.csv`](results/three-step-ranking.csv) splits
the same six source indicators into three independently normalised rankings
(0 = safest/best, 1 = least safe/worst within each step), grouping only
indicators that share a data-collection methodology:

- **Step 1 — Common Group:** homicide, robbery, burglary — the same
  Eurostat ICCS source, and the most cross-nationally comparable legal
  categories.
- **Step 2 — Rape + sexual assault:** same source, but the least
  comparable categories, since consent-based vs. force-based legal
  definitions and incident-counting rules differ by country and change
  over time (Sweden's 2018 law change, Poland's 2025 amendment). Read as
  recorded reporting intensity, not a directly comparable incidence rank.
- **Step 3 — Perception:** the EU-SILC household crime/violence/vandalism
  measure — a survey-based perception indicator, methodologically
  unrelated to the police-recorded indicators above.

Scores are not combined across steps. Poland and Lithuania rank in the
top four in all three steps. Sweden ranks 19th on the Common Group, 23rd
on rape + sexual assault, and 15th on perception. Greece ranks 6th on the
Common Group, 5th on rape + sexual assault, and 23rd on perception.

## OECD reference indicators

The result table also includes three indicators from the OECD "How's Life?" database, which underlies the Better Life Index safety dimension: the homicide rate (deaths per 100,000 inhabitants, from health statistics, so it differs from police-recorded homicide), and the share of people aged 15 and over who do not feel safe walking alone at night, for everyone and for women. Only 2024–2025 observations are used. Malta has no OECD safety data. Croatia, Romania, Switzerland, Greece, Bulgaria, Portugal, Germany, Denmark, Belgium, and France have a 2025 night-safety figure but no OECD homicide figure inside that window.

- Women are less likely than the average person to feel safe at night in every ranked country with this indicator, by roughly 2 to 13 percentage points.
- Denmark and Finland have low shares of people not feeling safe at night (11% and 13%) despite high recorded sexual-violence rates. Sweden has the highest recorded rape rate in the table, while 20% of people there report not feeling safe at night. Those figures do not by themselves explain why the recorded rates differ.
- The highest shares of women not feeling safe at night are in Greece (49%), Bulgaria (37%), Romania (36%), Belgium (36%) and Slovakia (35%); the lowest are in Switzerland (13%), Denmark (17%) and Slovenia (18%).

## Sources

Data were retrieved on **2026-12-08**. Ranked crime indicators use the latest observation in 2024–2025. The household indicator is the 2023 observation.

1. **Eurostat, Police-recorded offences by offence category** (`crim_off_cat`), rates per 100,000 inhabitants. Categories: intentional homicide, rape, sexual assault, robbery, and burglary of private residential premises. [Dataset](https://ec.europa.eu/eurostat/databrowser/view/crim_off_cat/default/table) · [API](https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/crim_off_cat)
2. **Eurostat, Crime, violence or vandalism in the area** (`ilc_mddw03`), EU Statistics on Income and Living Conditions (EU-SILC). Percentage of households with dependent children (`hhcomp=DCH`), total population irrespective of poverty-risk status (`rskpovth=TOTAL`). [Dataset](https://ec.europa.eu/eurostat/databrowser/view/ilc_mddw03/default/table) · [API](https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/ilc_mddw03)
3. **OECD, How's Life? database, Safety domain** (`DSD_HSL@DF_HSL_CWB`, version 1.1): homicides (deaths per 100,000 inhabitants) and not feeling safe at night (% aged 15+; Gallup World Poll), total and women. Reference columns only; not part of the score. [Better Life Index safety topic](https://www.oecdbetterlifeindex.org/topics/safety/) · [API](https://sdmx.oecd.org/public/rest/data/OECD.WISE.WDP,DSD_HSL@DF_HSL_CWB,1.1/all)

For additional source metadata and the full result-table description, see
[sources.md](https://github.com/llaagg/world-analysis-artefacts/blob/main/europe/schengen-safety/sources.md)
and
[results/README.md](https://github.com/llaagg/world-analysis-artefacts/blob/main/europe/schengen-safety/results/README.md).
