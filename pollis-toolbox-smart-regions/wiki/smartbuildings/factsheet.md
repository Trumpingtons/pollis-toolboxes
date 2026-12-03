# Smart Buildings and Energy Grids — Factsheet

**Smart Buildings and Energy Grids** computes, from open data that needs no account, five measures of how buildings and grids use energy: the load shape of a building and its time-of-week-and-temperature baseline ([Price (2010)](#ref-Pri2010a); [Mathieu et al. (2011)](#ref-MPKP2011a)), the variations of the heat load of a campus network ([Gadd and Werner (2013)](#ref-GW2013a)), all three from the hourly meters of the Building Data Genome 2 ([Miller et al. (2020)](#ref-MKPAP...2020a)); a battery beside a building and a photovoltaic system whose output comes from PVGIS ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)); and the electricity of France from RTE's éCO2mix ([RTE Réseau de transport d'électricité (2026)](#ref-RTE2026a)). The panel of the Smart Regions Toolbox reads the data into DuckDB with DuckDB.jl, schedules the battery with JuMP and HiGHS, and draws its charts with ECharts.jl ([Raasveldt and Mühleisen (2026)](#ref-RM2026a); [Dunning, Huchette and Lubin (2017)](#ref-DHL2017a); [Huangfu and Hall (2018)](#ref-HH2018a); [Zwitch (2026)](#ref-Zwi2026a)).

| Item | Smart Buildings and Energy Grids panel |
|---|---|
| **Purpose** | The energy and load shape of a building, the savings measured against its baseline, the heat load of a network, a battery that shaves the peak drawn from the grid, and the mix and carbon intensity of a national grid |
| **Input** | A Building of BDG2; a Baseline Year and Temperature Bins; a Site and Meter of heat, and a Base Plant; a Month, a photovoltaic system and a battery; the Days of éCO2mix |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`bdg2_buildings`, `bdg2_readings`, `bdg2_weather`, `load_shape`, `towt_fit`, `towt_predict`, `baseline_metrics`, `heat_variations`, `pvgis_hourly`, `battery_selfuse`, `battery_peakshave`, `eco2mix`, `columns_table`), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl), [JuMP.jl](https://github.com/jump-dev/JuMP.jl), [HiGHS.jl](https://github.com/jump-dev/HiGHS.jl) |
| **Tabs** | Smart Metering; Energy Baseline; District Heating; Microgrid; Grid Mix |
| **Account** | None |
| **Examples** | Robin_office_Antonina, an office of the site Robin, in London; the steam meters of the site Eagle; France over the last 14 days |

## What Each Tab of Smart Buildings and Energy Grids Computes

| Tab | Data | Computation | Table |
|---|---|---|---|
| Smart Metering | The hourly electricity of the buildings of a BDG2 site | Energy a year and square metre beside the buildings of the same use; Price's parameters of each day's load | `readings`, `intensity`, `buildings` |
| Energy Baseline | A building's hourly electricity and its site's temperature | A time-of-week-and-temperature model fitted to one year, its NMBE and CV(RMSE) ([Granderson et al. (2016)](#ref-GTCSJ...2016a)), and the energy avoided in the other | `baseline` |
| District Heating | The steam or hot-water meters of a BDG2 site | The hourly heat load of the network, its daily and seasonal variations, and the heat a base plant would deliver | `heat` |
| Microgrid | A building's hourly electricity and the hourly output of PVGIS at its site | A battery run by self-consumption or by linear programming to shave the peak drawn from the grid ([Oudalov, Cherkaoui and Beguin (2007)](#ref-OCB2007a)) | `schedule`, `pv` |
| Grid Mix | RTE's real-time éCO2mix | The consumption, its forecasts, the production by source and the carbon intensity every quarter of an hour | `grid` |

## Files Kept in the Folder of Smart Buildings and Energy Grids

The panel keeps its downloads in the folder smartbuildings of the Folder. The metadata and the weather of BDG2 are downloaded once; the file of a meter type is downloaded once and kept as Parquet, a row for each building and hour, so that later runs read it in seconds; the file of electricity meters is 175 MB, and turning it into Parquet takes a minute or two the first time. The answers of PVGIS are kept for each place, system and year; éCO2mix is downloaded once a day. The Export Next Steps write their CSV files to the same folder.

## What the Next Steps of Smart Buildings and Energy Grids Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Load by Hour of the Week, Near-Base and Near-Peak by Day, Measured and Baseline by Day, Load Against Temperature, Heat Load Duration Curve, Heat Load Against Temperature, First Week of the Schedule, Production by Source, Carbon Intensity and Consumption | The weekly profile; the daily parameters; the baseline beside the readings; the temperature dependence; the heat loads sorted; the heat signature; the battery at work; the mix; the carbon intensity |
| Diagnose | Buildings of the Site, Readings Check, Residuals by Hour of the Week, Meters Counted, Solar Output Check, Times Published | Other buildings to choose; gaps, zeros and flat runs; where the baseline misses; the meters in the network; the yield of the system; the times of éCO2mix |
| Compare | Buildings of the Same Use, Each Month, Each Year, Battery Sizes, Each Month of the Year, Forecasts Against Consumption | The building among all of BDG2; the baseline month by month; the two years of heat; smaller and larger batteries; the peak shaved each month; the forecast errors |
| Interpret | Base Load Through the Year, Avoided Energy, Temperature Slopes, Base Plant Sizes, Self-Consumption and Self-Sufficiency, Cleanest Hours of the Day | The load at night against the day; the savings; kW a degree; the heat of base plants of every size; the solar output used on site ([Luthander et al. (2015)](#ref-LWNP2015a)); the hours of lowest carbon intensity |
| Export | Save Daily Shape as CSV, Save Baseline as CSV, Save Heat Load as CSV, Save Schedule as CSV, Save Grid as CSV | The tables of the tab, as files |

## References

<a id="ref-DHL2017a"></a>Dunning, I., Huchette, J. and Lubin, M. (2017). JuMP: A Modeling Language for Mathematical Optimization. *SIAM Review*, 59(2), 295–320. [doi:10.1137/15M1020575](https://doi.org/10.1137/15M1020575)

<a id="ref-ECJRC2026a"></a>European Commission, Joint Research Centre (2026). PVGIS: Photovoltaic Geographical Information System, API Non-Interactive Service. [joint-research-centre.ec.europa.eu](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en)

<a id="ref-GW2013a"></a>Gadd, H. and Werner, S. (2013). Daily heat load variations in Swedish district heating systems. *Applied Energy*, 106, 47–55. [doi:10.1016/j.apenergy.2013.01.030](https://doi.org/10.1016/j.apenergy.2013.01.030)

<a id="ref-GTCSJ...2016a"></a>Granderson, J., Touzani, S., Custodio, C., Sohn, M. D., Jump, D. and Fernandes, S. (2016). Accuracy of automated measurement and verification (M&V) techniques for energy savings in commercial buildings. *Applied Energy*, 173, 296–308. [doi:10.1016/j.apenergy.2016.04.049](https://doi.org/10.1016/j.apenergy.2016.04.049)

<a id="ref-HH2018a"></a>Huangfu, Q. and Hall, J. A. J. (2018). Parallelizing the Dual Revised Simplex Method. *Mathematical Programming Computation*, 10(1), 119–142. [doi:10.1007/s12532-017-0130-5](https://doi.org/10.1007/s12532-017-0130-5)

<a id="ref-LWNP2015a"></a>Luthander, R., Widén, J., Nilsson, D. and Palm, J. (2015). Photovoltaic self-consumption in buildings: A review. *Applied Energy*, 142, 80–94. [doi:10.1016/j.apenergy.2014.12.028](https://doi.org/10.1016/j.apenergy.2014.12.028)

<a id="ref-MPKP2011a"></a>Mathieu, J. L., Price, P. N., Kiliccote, S. and Piette, M. A. (2011). Quantifying Changes in Building Electricity Use, With Application to Demand Response. *IEEE Transactions on Smart Grid*, 2(3), 507–518. [doi:10.1109/TSG.2011.2145010](https://doi.org/10.1109/TSG.2011.2145010)

<a id="ref-MKPAP...2020a"></a>Miller, C., Kathirgamanathan, A., Picchetti, B., Arjunan, P., Park, J. Y., Nagy, Z., Raftery, P., Hobson, B. W., Shi, Z. and Meggers, F. (2020). The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition. *Scientific Data*, 7, 368. [doi:10.1038/s41597-020-00712-x](https://doi.org/10.1038/s41597-020-00712-x)

<a id="ref-OCB2007a"></a>Oudalov, A., Cherkaoui, R. and Beguin, A. (2007). Sizing and Optimal Operation of Battery Energy Storage System for Peak Shaving Application. *2007 IEEE Lausanne Power Tech*, 621–625. [doi:10.1109/PCT.2007.4538388](https://doi.org/10.1109/PCT.2007.4538388)

<a id="ref-Pri2010a"></a>Price, P. (2010). *Methods for Analyzing Electric Load Shape and its Variability*. Berkeley, CA: Lawrence Berkeley National Laboratory. [doi:10.2172/985909](https://doi.org/10.2172/985909)

<a id="ref-RM2026a"></a>Raasveldt, M. and Mühleisen, H. (2026). DuckDB.jl: The DuckDB Julia package. [github.com/duckdb/DuckDB.jl](https://github.com/duckdb/DuckDB.jl)

<a id="ref-RTE2026a"></a>RTE Réseau de transport d'électricité (2026). Données éCO2mix nationales temps réel. [odre.opendatasoft.com/explore/dataset/eco2mix-national-tr](https://odre.opendatasoft.com/explore/dataset/eco2mix-national-tr/)

<a id="ref-Zwi2026a"></a>Zwitch, R. (2026). ECharts.jl: Julia Package for the Apache ECharts v6 Visualization Library. [github.com/randyzwitch/ECharts.jl](https://github.com/randyzwitch/ECharts.jl)

## See Also
- [Overview](overview.md) · [Load Shape](load-shape.md) · [Energy Baseline](energy-baseline.md) · [District Heating](district-heating.md) · [Microgrid](microgrid.md) · [Grid Mix](grid-mix.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
