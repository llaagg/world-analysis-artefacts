# Sources

Data retrieved on **2026-12-08**. Ranked crime indicators use the latest
observation in 2024–2025. The household-safety indicator is the 2023
observation because Eurostat has not published a 2024 or 2025 value. OECD
reference columns use the latest observation in the same 2024–2025 window.

1. **Eurostat, Police-recorded offences by offence category**
   (`crim_off_cat`), rates per 100,000 inhabitants. Categories:
   intentional homicide, rape, sexual assault, robbery, and burglary of
   private residential premises.
   - Dataset: <https://ec.europa.eu/eurostat/databrowser/view/crim_off_cat/default/table>
   - API: <https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/crim_off_cat>
2. **Eurostat, Crime, violence or vandalism in the area** (`ilc_mddw03`),
   EU Statistics on Income and Living Conditions (EU-SILC). Percentage of
   households with dependent children (`hhcomp=DCH`), total population
   irrespective of poverty-risk status (`rskpovth=TOTAL`).
   - Dataset: <https://ec.europa.eu/eurostat/databrowser/view/ilc_mddw03/default/table>
   - API: <https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/ilc_mddw03>

3. **OECD, How's Life? database, Safety domain**
   (`DSD_HSL@DF_HSL_CWB`, version 1.1), the data behind the Better Life
   Index safety dimension. Measures: homicides (deaths per 100,000
   inhabitants) and not feeling safe at night (% of people aged 15+;
   Gallup World Poll), total and women. Published as reference columns
   only; not part of the composite score. Malta has no OECD safety data.
   Several other ranked countries have a 2025 night-safety figure but no
   OECD homicide observation inside 2024–2025.
   - Topic: <https://www.oecdbetterlifeindex.org/topics/safety/>
   - API: <https://sdmx.oecd.org/public/rest/data/OECD.WISE.WDP,DSD_HSL@DF_HSL_CWB,1.1/all>

The EU Agency for Fundamental Rights' violence-against-women survey was
considered during the analysis but is not incorporated in the published
result table.
