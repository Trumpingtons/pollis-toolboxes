# Urban Climate and Environmental Resilience — Factsheet

**Urban Climate and Environmental Resilience** computes, from open data that needs no account, five measures of the environment of a city: the hourly air quality of its sampling points against the guideline levels of the World Health Organization and the limit values of the European Union ([European Environment Agency (2026)](#ref-EEA2026a); [World Health Organization (2021)](#ref-WHO2021a); [European Parliament and Council of the European Union (2008)](#ref-EPCEU2008a)); the sanitary checks of its drinking water ([Hub'Eau (2026)](#ref-Hub2026a)); the river levels and flood warnings around it now ([Environment Agency (2026b)](#ref-EA2026b)); the storm runoff of an urban stream ([Environment Agency (2026a)](#ref-EA2026a); [Hewlett and Hibbert (1967)](#ref-HH1967a); [Hawkins (1993)](#ref-Haw1993a)); and its urban heat island, from the hourly observations of weather stations ([Météo-France (2026)](#ref-MF2026a)). The panel of the Smart Regions Toolbox reads the data into DuckDB with DuckDB.jl and draws its charts with ECharts.jl ([Raasveldt and Mühleisen (2026)](#ref-RM2026a); [Quinn (2023)](#ref-Qui2023c); [Zwitch (2026)](#ref-Zwi2026a)).

| Item | Urban Climate and Environmental Resilience panel |
|---|---|
| **Purpose** | The air a city breathes, the water it drinks, the rivers that may flood it, the runoff of its storms and the heat it holds |
| **Input** | A Country, City and Year of the EEA; a French Commune and Year; a place in England and a Distance; a flow gauge in England, its Rain Gauges, Dry Hours and Least Rain; French Departments, a City Station, a Weather Station and the distances of the rural stations |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`eea_airquality`, `eea_cities`, `drinking_water`, `river_levels`, `level_history`, `flood_warnings`, `hydrology_stations`, `hydrology_readings`, `storm_events`, `event_quickflow`, `curve_number`, `curve_runoff`, `baseflow_index`, `flashiness`, `meteofrance_hourly`, `columns_table`), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl) |
| **Tabs** | Air Quality; Drinking Water; River Levels; Urban Runoff; Urban Heat Island |
| **Account** | None |
| **Examples** | Bordeaux in 2024; the tap water of Bordeaux in 2024; the rivers of York now; Pymmes Brook at Silver Street, in north London, in 2024; Paris-Montsouris against the stations 30 to 60 km around it in 2025 |

## What Each Tab of Urban Climate and Environmental Resilience Computes

| Tab | Data | Computation | Table |
|---|---|---|---|
| Air Quality | The hourly NO2, PM10, PM2.5 and O3 of the sampling points of a city, from the EEA | Valid hours, annual means, daily means and the largest 8-hour mean of O3 of each day, against the WHO guideline levels and the EU limit values | `air`, `daily`, `ozone` |
| Drinking Water | The results of the sanitary checks of the water of a French commune, from Hub'Eau | The samples complying with the quality limits and references, and the results outside them | `water`, `checks`, `outside` |
| River Levels | The latest river levels of the Environment Agency's stations around a place in England | The level of each station within its typical range, against its records; the flood alerts and warnings in force | `levels`, `floods`, `history` |
| Urban Runoff | The flow every 15 minutes at a gauge in England and the rain of the gauges nearby | The storms of the year, their quickflow above Hewlett and Hibbert's line, runoff coefficient, lag and curve number | `flow`, `rainfall`, `storms` |
| Urban Heat Island | The hourly observations of Météo-France's stations in a group of departments | The hourly temperature of a city station less the mean of the rural stations, by hour, season, wind and cloud | `weather`, `stations`, `island` |

## Files Kept in the Folder of Urban Climate and Environmental Resilience

The panel keeps its downloads in the folder urbanclimate of the Folder. The files of the EEA, Hub'Eau, the Environment Agency's Hydrology API and Météo-France are kept for each city, commune, gauge or department and year, and those of the current year are downloaded again once a day. River Levels reads the levels and the warnings of the moment, and keeps nothing. The Export Next Steps write their CSV files to the same folder.

## What the Next Steps of Urban Climate and Environmental Resilience Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Daily Means, Hour of the Day, A Parameter Through the Year, Last Four Weeks, Largest Storm, Runoff Against Rain, Heat Island by Hour of the Day | The daily means of a pollutant; the hours of high concentrations; a parameter of drinking water; the recent level of a river; the hydrograph of a storm; quickflow against rain; the heat island through the day |
| Diagnose | Cities of the Country, Valid Hours by Month, Results Outside the Limits and References, Parameters Measured, Readings Now, Gauges Nearby, Readings Check, Rural Stations | Other cities to choose; the months with missing hours; each result outside a limit or reference; the parameters to draw; stale readings; other flow gauges; the quality grades of the readings; the stations and their distances |
| Compare | Sampling Points by Month, Networks, Levels Against Records, Baseflow and Flashiness by Year, Stations within the City | The points through the year; the distribution networks; the level against the highest recent and on record; ten years of a stream ([Nathan and McMahon (1990)](#ref-NM1990a); [Baker et al. (2004)](#ref-BRLK2004a)); the stations of the city |
| Interpret | Worst Days, Key Parameters, Flood Warnings Around, Curve Numbers by Rank, Heat Island by Wind and Cloud, Tropical Nights | The days of highest particulate matter; the parameters most watched; the warnings over a wider area; Hawkins's curve numbers and design runoff; the weather of the heat island ([Morris, Simmonds and Plummer (2001)](#ref-MSP2001a)); the nights above 20 °C ([Zhang et al. (2011)](#ref-ZAHJK...2011a)) |
| Export | Save Daily Means as CSV, Save Results as CSV, Save Levels as CSV, Save Storms as CSV, Save Heat Island as CSV | The tables of the tab, as files |

## References

<a id="ref-BRLK2004a"></a>Baker, D. B., Richards, R. P., Loftus, T. T. and Kramer, J. W. (2004). A new flashiness index: characteristics and applications to midwestern rivers and streams. *Journal of the American Water Resources Association*, 40(2), 503–522. [doi:10.1111/j.1752-1688.2004.tb01046.x](https://doi.org/10.1111/j.1752-1688.2004.tb01046.x)

<a id="ref-EA2026a"></a>Environment Agency (2026a). Hydrology API. [environment.data.gov.uk/hydrology/doc/reference](https://environment.data.gov.uk/hydrology/doc/reference)

<a id="ref-EA2026b"></a>Environment Agency (2026b). Real Time flood-monitoring API. [environment.data.gov.uk/flood-monitoring/doc/reference](https://environment.data.gov.uk/flood-monitoring/doc/reference)

<a id="ref-EEA2026a"></a>European Environment Agency (2026). Air Quality Download Service. [eeadmz1-downloads-webapp.azurewebsites.net](https://eeadmz1-downloads-webapp.azurewebsites.net/)

<a id="ref-EPCEU2008a"></a>European Parliament and Council of the European Union (2008). Directive 2008/50/EC of the European Parliament and of the Council of 21 May 2008 on ambient air quality and cleaner air for Europe. *Official Journal of the European Union*, L 152, 1–44. [eur-lex.europa.eu/eli/dir/2008/50/oj](https://eur-lex.europa.eu/eli/dir/2008/50/oj)

<a id="ref-Haw1993a"></a>Hawkins, R. H. (1993). Asymptotic Determination of Runoff Curve Numbers from Data. *Journal of Irrigation and Drainage Engineering*, 119(2), 334–345. [doi:10.1061/(ASCE)0733-9437(1993)119:2(334)](https://doi.org/10.1061/(ASCE)0733-9437(1993)119:2(334))

<a id="ref-HH1967a"></a>Hewlett, J. D. and Hibbert, A. R. (1967). Factors affecting the response of small watersheds to precipitation in humid areas. In Sopper, W. E. and Lull, H. W. (eds.), *Forest Hydrology*, 275–290. Oxford: Pergamon Press.

<a id="ref-Hub2026a"></a>Hub'Eau (2026). API Qualité de l'eau potable. [hubeau.eaufrance.fr/page/api-qualite-eau-potable](https://hubeau.eaufrance.fr/page/api-qualite-eau-potable)

<a id="ref-MSP2001a"></a>Morris, C. J. G., Simmonds, I. and Plummer, N. (2001). Quantification of the Influences of Wind and Cloud on the Nocturnal Urban Heat Island of a Large City. *Journal of Applied Meteorology*, 40(2), 169–182. [doi:10.1175/1520-0450(2001)040<0169:QOTIOW>2.0.CO;2](https://doi.org/10.1175/1520-0450(2001)040<0169:QOTIOW>2.0.CO;2)

<a id="ref-MF2026a"></a>Météo-France (2026). Données climatologiques de base - horaires. [www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires](https://www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires/)

<a id="ref-NM1990a"></a>Nathan, R. J. and McMahon, T. A. (1990). Evaluation of automated techniques for base flow and recession analyses. *Water Resources Research*, 26(7), 1465–1473. [doi:10.1029/WR026i007p01465](https://doi.org/10.1029/WR026i007p01465)

<a id="ref-Qui2023c"></a>Quinn, J. (2023). Tables.jl: An interface for tables in Julia. [github.com/JuliaData/Tables.jl](https://github.com/JuliaData/Tables.jl)

<a id="ref-RM2026a"></a>Raasveldt, M. and Mühleisen, H. (2026). DuckDB.jl: The DuckDB Julia package. [github.com/duckdb/DuckDB.jl](https://github.com/duckdb/DuckDB.jl)

<a id="ref-WHO2021a"></a>World Health Organization (2021). *WHO global air quality guidelines: particulate matter (PM2.5 and PM10), ozone, nitrogen dioxide, sulfur dioxide and carbon monoxide*. Geneva: World Health Organization. [iris.who.int/handle/10665/345334](https://iris.who.int/handle/10665/345334)

<a id="ref-ZAHJK...2011a"></a>Zhang, X., Alexander, L., Hegerl, G. C., Jones, P., Klein Tank, A., Peterson, T. C., Trewin, B. and Zwiers, F. W. (2011). Indices for monitoring changes in extremes based on daily temperature and precipitation data. *WIREs Climate Change*, 2(6), 851–870. [doi:10.1002/wcc.147](https://doi.org/10.1002/wcc.147)

<a id="ref-Zwi2026a"></a>Zwitch, R. (2026). ECharts.jl: Julia Package for the Apache ECharts v6 Visualization Library. [github.com/randyzwitch/ECharts.jl](https://github.com/randyzwitch/ECharts.jl)

## See Also
- [Overview](overview.md) · [Air Quality](air-quality.md) · [Drinking Water](drinking-water.md) · [River Levels](river-levels.md) · [Urban Runoff](urban-runoff.md) · [Urban Heat Island](urban-heat-island.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
