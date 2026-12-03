# Smart Waste and Circular Economy — Factsheet

**Smart Waste and Circular Economy** computes, from open data that needs no account, five views of the waste of a city and a country: the daily fill levels of the smart bins of Wyndham City Council, in Victoria, Australia, and the collections they reveal ([Wyndham City Council (2023)](#ref-WCC2023a)); a collection round through the sites with a bin due on a day, on OpenStreetMap's streets ([Croes (1958)](#ref-Cro1958a); [Rosenkrantz, Stearns and Lewis (1977)](#ref-RSL1977a)); the monthly tonnage of the collections of a community district of New York City ([New York City Department of Sanitation (2026)](#ref-NYCDS2026a)); the municipal waste of a European country against the EU's targets ([Eurostat (2026d)](#ref-Eur2026d); [Eurostat (2026e)](#ref-Eur2026e); [European Parliament and Council of the European Union (2018a)](#ref-EPCEU2018a); [European Parliament and Council of the European Union (2018c)](#ref-EPCEU2018c)); and its circular material use and the recycling of its packaging ([Eurostat (2026g)](#ref-Eur2026g); [Eurostat (2026f)](#ref-Eur2026f); [European Parliament and Council of the European Union (2018b)](#ref-EPCEU2018b)). The panel of the Smart Regions Toolbox reads the data into DuckDB with DuckDB.jl and draws its charts with ECharts.jl ([Raasveldt and Mühleisen (2026)](#ref-RM2026a); [Quinn (2023)](#ref-Qui2023c); [Zwitch (2026)](#ref-Zwi2026a)).

| Item | Smart Waste and Circular Economy panel |
|---|---|
| **Purpose** | How often smart bins are emptied and how full, a round that serves only the bins due, the tonnage a city collects by stream, and how far a country is from the EU's targets for waste and packaging |
| **Input** | The Stream of the bins; a Day, the level at which a bin is Due At and a Start Site; a District of New York City and a From Year; a Country of Eurostat and a From Year |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`wyndham_bins`, `bin_cycles`, `collection_tour`, `osm_streets`, `street_network`, `nearest_node`, `travel_matrix`, `dsny_tonnage`, `eurostat`, `columns_table`), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl) |
| **Tabs** | Bin Sensors; Collection Route; Waste Tonnage; Municipal Waste; Circular Economy |
| **Account** | None |
| **Examples** | The 33 bins of Wyndham from 2018 to 2021; a round on 15 November 2019 from Watton Plaza Werribee; Brooklyn's community district 6 from 2015; Portugal from 2010 |

## What Each Tab of Smart Waste and Circular Economy Computes

| Tab | Data | Computation | Table |
|---|---|---|---|
| Bin Sensors | The daily fullness of the smart bins of Wyndham City Council, from 2018 to 2021 | The collections between readings, the days between them, the fullness before each, the share of readings at the threshold and the rise of the fullness a day | `bins`, `cycles` |
| Collection Route | The bins due on a day, and OpenStreetMap's streets between their sites | The travel times between the sites, and a round through the sites due by the nearest-neighbour rule and 2-opt, beside a round of every site | `bins`, `segments`, `network` |
| Waste Tonnage | The monthly tons that New York City's Department of Sanitation collects in each community district since 1990 | The tons of refuse, paper, MGP and organics each year, and the share diverted from refuse, beside the city | `tonnage`, `streams` |
| Municipal Waste | Eurostat's municipal waste by waste management operation and recycling rate | The kilograms per inhabitant generated, recycled, composted, incinerated and landfilled, the share landfilled, and the recycling rate against the EU's | `municipal`, `treatment` |
| Circular Economy | Eurostat's circular material use rate and packaging waste | The circular material use rate against the EU's, and the recycling of packaging by material against the targets of 2025 and 2030 | `circular`, `packaging` |

## Files Kept in the Folder of Smart Waste and Circular Economy

The panel keeps its downloads in the folder smartwaste of the Folder. The fill levels of Wyndham's bins, a record that ends in 2021, are downloaded once; the streets of OpenStreetMap around the sites are kept as well. The tonnage of New York City is downloaded again once a day, and the file of the day before removed. Eurostat's tables are read when the tab runs, and not kept. The Export Next Steps write their CSV files to the same folder.

## What the Next Steps of Smart Waste and Circular Economy Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Fullness Through a Month, Day of the Week, Round Drawn, Month by Month, Treatment Through the Years, Recycling Rate Against the Targets, Circular Material Use Through the Years, Packaging by Material | The fullness of a site's bins day by day; the fullness and the collections by weekday; the order of the round on a map of the sites; the tons of a district each month; the treatment of a country's waste; its recycling rate beside the targets; its circular material use; its packaging by material |
| Diagnose | Readings Check, Snapping Check, Districts, Months Reported, Flags of the Data, Packaging Rates and Rules | The days without a reading and the alerts of each bin; each site's distance to the street network; the districts to choose; the months missing; Eurostat's flags; the two rules of the packaging rates |
| Compare | General and Recycling, A Month of Rounds, Boroughs, Countries (Municipal Waste), Countries (Circular Economy) | The two bins of each site; the rounds of each day of a month; the five boroughs; the countries of Europe |
| Interpret | Fullness When Emptied, Due Levels, Seasons, Gap to the Targets, Packaging per Inhabitant | How full the bins were when emptied; the rounds at other levels of fullness; the months of the year; the points to the targets; the packaging of a person beside the EU's |
| Export | Save Cycles as CSV, Save Round as CSV, Save Tonnage as CSV, Save Municipal Waste as CSV, Save Circular Economy as CSV | The tables of the tab, as files |

## References

<a id="ref-Cro1958a"></a>Croes, G. A. (1958). A Method for Solving Traveling-Salesman Problems. *Operations Research*, 6(6), 791–812. [doi:10.1287/opre.6.6.791](https://doi.org/10.1287/opre.6.6.791)

<a id="ref-EPCEU2018a"></a>European Parliament and Council of the European Union (2018a). Directive (EU) 2018/851 of the European Parliament and of the Council of 30 May 2018 amending Directive 2008/98/EC on waste. *Official Journal of the European Union*, L 150, 109–140. [eur-lex.europa.eu/eli/dir/2018/851/oj](https://eur-lex.europa.eu/eli/dir/2018/851/oj)

<a id="ref-EPCEU2018b"></a>European Parliament and Council of the European Union (2018b). Directive (EU) 2018/852 of the European Parliament and of the Council of 30 May 2018 amending Directive 94/62/EC on packaging and packaging waste. *Official Journal of the European Union*, L 150, 141–154. [eur-lex.europa.eu/eli/dir/2018/852/oj](https://eur-lex.europa.eu/eli/dir/2018/852/oj)

<a id="ref-EPCEU2018c"></a>European Parliament and Council of the European Union (2018c). Directive (EU) 2018/850 of the European Parliament and of the Council of 30 May 2018 amending Directive 1999/31/EC on the landfill of waste. *Official Journal of the European Union*, L 150, 100–108. [eur-lex.europa.eu/eli/dir/2018/850/oj](https://eur-lex.europa.eu/eli/dir/2018/850/oj)

<a id="ref-Eur2026d"></a>Eurostat (2026d). Municipal waste by waste management operations (env_wasmun). [ec.europa.eu/eurostat/databrowser/view/env_wasmun/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_wasmun/default/table)

<a id="ref-Eur2026e"></a>Eurostat (2026e). Recycling rate of municipal waste (cei_wm011). [ec.europa.eu/eurostat/databrowser/view/cei_wm011/default/table](https://ec.europa.eu/eurostat/databrowser/view/cei_wm011/default/table)

<a id="ref-Eur2026f"></a>Eurostat (2026f). Packaging waste by waste management operations (env_waspac). [ec.europa.eu/eurostat/databrowser/view/env_waspac/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_waspac/default/table)

<a id="ref-Eur2026g"></a>Eurostat (2026g). Circular material use rate (env_ac_cur). [ec.europa.eu/eurostat/databrowser/view/env_ac_cur/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_ac_cur/default/table)

<a id="ref-NYCDS2026a"></a>New York City Department of Sanitation (2026). DSNY Monthly Tonnage Data. [data.cityofnewyork.us/City-Government/DSNY-Monthly-Tonnage-Data/ebb7-mvp5](https://data.cityofnewyork.us/City-Government/DSNY-Monthly-Tonnage-Data/ebb7-mvp5)

<a id="ref-Qui2023c"></a>Quinn, J. (2023). Tables.jl: An interface for tables in Julia. [github.com/JuliaData/Tables.jl](https://github.com/JuliaData/Tables.jl)

<a id="ref-RM2026a"></a>Raasveldt, M. and Mühleisen, H. (2026). DuckDB.jl: The DuckDB Julia package. [github.com/duckdb/DuckDB.jl](https://github.com/duckdb/DuckDB.jl)

<a id="ref-RSL1977a"></a>Rosenkrantz, D. J., Stearns, R. E. and Lewis, P. M., II (1977). An Analysis of Several Heuristics for the Traveling Salesman Problem. *SIAM Journal on Computing*, 6(3), 563–581. [doi:10.1137/0206041](https://doi.org/10.1137/0206041)

<a id="ref-WCC2023a"></a>Wyndham City Council (2023). Wyndham Smart Bin Daily Fill level. [data.gov.au/data/dataset/wyndham-smart-bin-fill-level-historical](https://data.gov.au/data/dataset/wyndham-smart-bin-fill-level-historical)

<a id="ref-Zwi2026a"></a>Zwitch, R. (2026). ECharts.jl: Julia Package for the Apache ECharts v6 Visualization Library. [github.com/randyzwitch/ECharts.jl](https://github.com/randyzwitch/ECharts.jl)

## See Also
- [Overview](overview.md) · [Bin Sensors](bin-sensors.md) · [Collection Rounds](collection-rounds.md) · [Waste Tonnage](waste-tonnage.md) · [Municipal Waste](municipal-waste.md) · [Circular Economy](circular-economy.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
