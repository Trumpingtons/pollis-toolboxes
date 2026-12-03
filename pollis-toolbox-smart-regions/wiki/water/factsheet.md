# Water Resources and Irrigation — Factsheet

**Water Resources and Irrigation** computes, from open data that needs no account, six views of the water of a place: the water a crop uses through a season by the method of FAO-56 ([Allen et al. (1998)](#ref-APRS1998a)), from the daily weather of the ERA5 reanalysis ([Hersbach et al. (2020)](#ref-HBBHH...2020a)); the water balance of the crop's root zone, with the soil of SoilGrids ([Poggio et al. (2021)](#ref-PSBHK...2021a)); the Standardised Precipitation Index of the rain ([McKee, Doesken and Kleist (1993)](#ref-MDK1993a)); and, in France, the level of a well, the low flows of a river and the water drawn from the resource, from Hub'Eau ([Hub'Eau (2026b)](#ref-Hub2026b); [Hub'Eau (2026c)](#ref-Hub2026c); [Hub'Eau (2026d)](#ref-Hub2026d)).

| Item | Water Resources and Irrigation panel |
|---|---|
| **Purpose** | How much water a crop uses through a season and how much more than the rain gives, when its root zone runs short without irrigation and how much irrigation would avoid it, how dry the last months were, how an aquifer rises and falls and whether its level has a trend, how low a river falls each year, and how much water is drawn around a place and for what |
| **Input** | A place by Longitude and Latitude; for Crop Water Need and Soil Water Balance the Sowing date, the crop coefficients Kc Initial, Kc Mid and Kc End and the lengths of the four stages, and for Soil Water Balance the Root Depth and the Depletion Fraction; for Drought Index the Scale; for Groundwater Levels a Radius and a Well; for River Low Flows a Radius and a Gauge; for Water Withdrawals a Radius |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`era5_daily`, `vapour_pressure`, `wind_2m`, `reference_et`, `crop_coefficient`, `soilgrids`, `available_water`, `soil_water_balance`, `precipitation_spi`, `groundwater_wells`, `groundwater_levels`, `mann_kendall`, `sens_slope`, `river_gauges`, `river_flows`, `low_flows`, `flow_duration`, `dry_quantile`, `water_withdrawals`, `around`), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl), [ArchGDAL.jl](https://github.com/yeesian/ArchGDAL.jl) |
| **Tabs** | Crop Water Need; Soil Water Balance; Drought Index; Groundwater Levels; River Low Flows; Water Withdrawals |
| **Account** | None |
| **Examples** | A place of the Beauce near Voves, France, 1.6827, 48.2278, in every tab: grain maize sown on 20 April 2022, with the coefficients and stages that FAO-56 gives for it, for Crop Water Need and Soil Water Balance; the well and the river gauge that Groundwater Levels and River Low Flows choose near the place |

## What Each Tab of Water Resources and Irrigation Computes

| Tab | Data | Computation | Table |
|---|---|---|---|
| Crop Water Need | ERA5's daily highest and lowest temperature, dew point, wind at 10 m, solar radiation, surface pressure and rain at the place, through Open-Meteo, from 1991 to the end of the season | The reference evapotranspiration of each day by the FAO Penman-Monteith equation, the crop coefficient of each day, the crop's water use and the rain, month by month, beside the same days of each year from 1991 to 2020 | `weather` |
| Soil Water Balance | The same weather, and SoilGrids' sand, clay and organic carbon at six depths within 125 m of the place | The total and readily available water of the root zone, its daily depletion without irrigation and with irrigation at the readily available water, the days of water stress, and the irrigation the same season needed in each year from 1991 to 2020 | `weather`, `soil` |
| Drought Index | ERA5's daily rain at the place from 1981 to the last month ended 10 days ago or more | The Standardised Precipitation Index of 1, 3, 6 or 12 months of every month, fitted on 1991 to 2020, its class, and the dry spells | `rain` |
| Groundwater Levels | The wells of France's network of groundwater levels within the Radius, and the daily levels of one | The level by month and by year, and the trend of the yearly mean level by the Mann-Kendall test and Sen's slope | `wells`, `levels` |
| River Low Flows | The gauging stations of France within the Radius, and the daily mean flows of one | The VCN3, VCN10 and QMNA of each complete year, the QMNA5, the flows exceeded 50%, 90% and 95% of the time, and the trend of the VCN10 | `gauges`, `flows` |
| Water Withdrawals | The yearly volumes of the water works within the Radius, from the national register of water withdrawals (BNPE) | The works and volumes by use and by source, and the volumes of each year for irrigation, drinking water and other uses | `withdrawals` |

## Files Kept in the Folder of Water Resources and Irrigation

The panel keeps its downloads in the folder water of the Folder. ERA5's daily weather is kept as a CSV file for each place, period and set of variables, and the GeoTIFFs of SoilGrids in the folder soilgrids. The answers of Hub'Eau for the wells, gauges and withdrawals of a box are kept for the day, and the levels of a well and the flows of a gauge ten years at a time, the last ten years being read again on a later day. The Export Next Steps write their files in the folder water.

## What the Next Steps of Water Resources and Irrigation Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Water Use Through the Season, Need Against the Normal, Depletion of the Root Zone, SPI Since 1981, Level Through the Years, Wells Around the Place, Low Flows Year by Year, Flow-Duration Curve, Volumes by Use, Works on the Map | The reference evapotranspiration, crop water use, rain and crop coefficient of each day; the crop water use less the rain summed from sowing against 1991 to 2020; the depletion without and with irrigation against the readily and total available water; the index of every month; the level of every day measured; the wells on a map; the VCN3, VCN10 and QMNA of each year with the QMNA5; the share of time each flow was equalled or exceeded; the volume of each year by use; the works on a map by use |
| Diagnose | Days Without Weather, Water Held by Each Layer, Months of Rain, Gaps in the Record, Years Left Out and Status, Status of the Volumes | The days without a reference evapotranspiration and the size of ERA5's cells; the sand, clay and water of each depth of SoilGrids; the months with days missing; the years measured on fewer than 300 days and the longest gaps; the years without a flow on every day and the status of the flows; the volumes by status, and the works that report in some years only |
| Interpret | Water Use by Stage, Irrigation Dates, Dry Spells, Four Scales Side by Side, Trend Month by Month, Driest Years, Irrigation and the Summer's Rain | The dates and water of the four stages; each irrigation and its depth; every dry spell, the longest first; the index of 1, 3, 6 and 12 months for the last twelve months; the trend of the mean level of each calendar month; the ten years of lowest QMNA; the yearly irrigation volume beside the rain of April to September |
| Export | Save the Season, Save the Balance, Save the Index, Save the Levels, Save the Low Flows, Save the Withdrawals | The tables of the tab, as CSV files |

## References

<a id="ref-APRS1998a"></a>Allen, R. G., Pereira, L. S., Raes, D. and Smith, M. (1998). *Crop Evapotranspiration: Guidelines for Computing Crop Water Requirements*. Rome: FAO Irrigation and Drainage Paper 56. [www.fao.org/4/x0490e/x0490e00.htm](https://www.fao.org/4/x0490e/x0490e00.htm)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-Hub2026b"></a>Hub'Eau (2026b). API Piézométrie. [hubeau.eaufrance.fr/page/api-piezometrie](https://hubeau.eaufrance.fr/page/api-piezometrie)

<a id="ref-Hub2026c"></a>Hub'Eau (2026c). API Hydrométrie. [hubeau.eaufrance.fr/page/api-hydrometrie](https://hubeau.eaufrance.fr/page/api-hydrometrie)

<a id="ref-Hub2026d"></a>Hub'Eau (2026d). API Prélèvements en eau. [hubeau.eaufrance.fr/page/api-prelevements-eau](https://hubeau.eaufrance.fr/page/api-prelevements-eau)

<a id="ref-MDK1993a"></a>McKee, T. B., Doesken, N. J. and Kleist, J. (1993). The Relationship of Drought Frequency and Duration to Time Scales. *Proceedings of the 8th Conference on Applied Climatology*, 179–184.

<a id="ref-PSBHK...2021a"></a>Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E. and Rossiter, D. (2021). SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty. *SOIL*, 7(1), 217–240. [doi:10.5194/soil-7-217-2021](https://doi.org/10.5194/soil-7-217-2021)

## See Also
- [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Crop Evapotranspiration](crop-evapotranspiration.md) · [Soil Water Balance](soil-water-balance.md) · [Drought Index](drought-index.md) · [Groundwater Trends](groundwater-trends.md) · [Low Flows](low-flows.md) · [Water Withdrawals](water-withdrawals.md)
