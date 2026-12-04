# Renewable Energy Siting — Factsheet

**Renewable Energy Siting** computes, from open data that needs no account, six views of where solar and wind power could go: the yearly and monthly output of 1 kWp from the hourly radiation of PVGIS ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)), fixed and on trackers; the wind of ERA5 ([Hersbach et al. (2020)](#ref-HBBHH...2020a)) by its Weibull distribution ([Justus et al. (1978)](#ref-JHMG1978a); [Seguro and Lambert (2000)](#ref-SL2000a)) and through a turbine's power curve ([Duffy (2020)](#ref-Duf2020a)); the land left for solar parks after exclusions, in the manner of land-restriction scenarios ([Ruiz et al. (2019)](#ref-RNTSZ...2019a)); the distance to OpenStreetMap's power lines and substations ([Haklay and Weber (2008)](#ref-HW2008a)) by an exact distance transform ([Felzenszwalb and Huttenlocher (2012)](#ref-FH2012a)); the plants already built; and solar and wind output in the same place, hour by hour ([Jurasz et al. (2020)](#ref-JCKGB2020a)).

| Item | Renewable Energy Siting panel |
|---|---|
| **Purpose** | How much a photovoltaic system produces in a place and how much a tracker adds; how strong and steady the wind is and what a turbine would produce; how much land is left for solar parks and how many MW it could hold; how far the land is from the grid; what is already built; and whether solar and wind fill each other's gaps |
| **Input** | A place by Longitude and Latitude for every tab, with a Radius for Suitable Land, Distance to the Grid and Existing Plants; for Solar Yield the System Losses, From and To; for Wind Resource the Turbine, From and To; for Suitable Land the Land Allowed, Steepest Slope, From Built-Up, Smallest Patch and Hectares per MW; for Distance to the Grid the Lowest Voltage; for Solar and Wind Together the Share of Solar, Turbine, From and To |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`pvgis_series`, `era5_hourly`, `weibull_fit`, `wind_power_density`, `turbine_curve`, `turbine_output`, `wind_sectors`, `copernicus_dem`, `land_cover`, `terrain_slope`, `osm_protected`, `burned_cells`, `distance_to`, `patches`, `osm_power`, `utm_grid`, `cell_polygons`, `around`, `geojson`), [ArchGDAL.jl](https://github.com/yeesian/ArchGDAL.jl), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl) |
| **Tabs** | Solar Yield; Wind Resource; Suitable Land; Distance to the Grid; Existing Plants; Solar and Wind Together |
| **Account** | None |
| **Examples** | Near the Noor Ouarzazate solar complex, Morocco, for Solar Yield; Caithness, Scotland, for Wind Resource; Daimiel, in La Mancha, Spain, beside the national park of the Tablas de Daimiel, for Suitable Land; De Aar, in South Africa's Northern Cape, for Distance to the Grid; Ringkøbing, in the west of Jutland, Denmark, for Existing Plants; south Connemara, on Galway Bay, Ireland, for Solar and Wind Together |

## What Each Tab of Renewable Energy Siting Computes

| Tab | Data | Computation | Result |
|---|---|---|---|
| Solar Yield | PVGIS's hourly output of 1 kWp, from 2005 to 2023 | The output of a year and of each month, fixed at the slope and azimuth PVGIS finds best, on a single-axis tracker and on a two-axis tracker, with their capacity factors | `pv_systems`, `pv_monthly`, tables `pv_fixed`, `pv_single_axis`, `pv_two_axis` |
| Wind Resource | ERA5's hourly wind at 10 m and 100 m and its direction at 100 m, through Open-Meteo; a power curve of NREL's turbine models | The Weibull distribution at 100 m by maximum likelihood and by moments, the wind power density, the speed at the hub by a power law, the turbine's gross capacity factor, and the winds by direction | `weibull_ml`, `weibull_moments`, `turbine`, `turbine_kw`, `wind_by_direction` |
| Suitable Land | The Copernicus DEM GLO-30; ESA WorldCover 2021; OpenStreetMap's protected areas | The cells of 30 m left after excluding land cover, slope, the surroundings of built-up land and protected areas, those in patches of the Smallest Patch or more, and the MW they could hold | `exclusions`, `suitable`, `patch_ha` |
| Distance to the Grid | OpenStreetMap's power lines and substations, through the Overpass API | The km from each cell of 100 m to the nearest line and to the nearest substation of the Lowest Voltage or more | `km_to_line`, `km_to_substation`, tables `power_lines`, `substations` |
| Existing Plants | OpenStreetMap's power plants and generators, through the Overpass API | The plants and generators of each source, their output in MW, the area of the plants and their hectares per MW | `plant_sources`, `generator_sources`, tables `power_plants`, `generators` |
| Solar and Wind Together | PVGIS's hourly output of 1 kWp, fixed; ERA5's hourly wind; a power curve | The hourly capacity factor of solar, wind and a mix of both, their correlation over hours, days and months, and the hours and days of low output | `solar_cf`, `wind_cf_hourly`, `mix_cf` |

## Files Kept in the Folder of Renewable Energy Siting

The panel keeps its downloads in the folder siting of the Folder: the answers of PVGIS in the folder pvgis, ERA5's hours from Open-Meteo in the folder era5, the power curves and specifications of the turbines in the folder turbines, the tiles of the Copernicus DEM read for a place in the folder dem, the windows of ESA WorldCover as GeoTIFFs, and the answers of the Overpass API in the folder osm. Each is downloaded once for a place and its settings. The Export Next Steps write their files in the folder siting.

## Attribution of the Data of Renewable Energy Siting

PVGIS is a service of the European Commission's Joint Research Centre ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)); ERA5 is produced by ECMWF within the Copernicus Climate Change Service ([Hersbach et al. (2020)](#ref-HBBHH...2020a)) and read through Open-Meteo's Historical Weather API ([Open-Meteo (2026)](#ref-Ope2026b)); the power curves come from NREL's turbine-models, under the BSD 3-Clause licence ([Duffy (2020)](#ref-Duf2020a)); the Copernicus DEM is provided by the European Space Agency and Airbus ([European Space Agency and Airbus (2022)](#ref-ESAA2022a)), and ESA WorldCover under CC BY 4.0 ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)). OpenStreetMap is open data under the Open Database License, to be credited to OpenStreetMap and its contributors ([OpenStreetMap Foundation (2026)](#ref-OSMF2026b)).

## What the Next Steps of Renewable Energy Siting Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Output by Month, An Average Day in June and December, Speeds and the Weibull Fit, Wind by Direction, Suitable Land on the Map, What Each Exclusion Removes, The Grid on the Map, Distance to a Substation on the Map, Plants on the Map, Capacity by Source, Month by Month, The Average Day | The output of each mounting by month; the output by hour in June and December; the share of the hours at each speed with the two fits; the hours by direction; the cells suitable or the first exclusion that removes them, on a map; the land left after each exclusion; the lines by voltage and the substations on a map; the distance to a substation on a map; the plants and generators by source on a map; the MW of each source; the capacity factors of solar, wind and the mix by month and by hour |
| Diagnose | Year by Year, The Fit Against the Hours, Each Exclusion Alone, Lines Without a Voltage, What the Tags Leave Out, Correlation Month by Month | The output of each year; the shares of the hours against the fits, and the power density of each; the land each exclusion removes on its own and alone; the lines and substations without a voltage; the plants and generators without a source, output or area; the correlation within each month |
| Interpret | Gain of Tracking by Month, Output by Month, Every Turbine Here, Suitable Land by Steepest Slope, Suitable Land by Class, Plants and Their Nearest Substation, Plants by Start Year, Largest Plants, Every Share of Solar | What each tracker adds by month; the speed at the hub and the capacity factor by month and year; every turbine offered at its own hub; the suitable land at slopes of 1 to 15 degrees; the suitable land by class and its patches by size; each plant's distance to a substation; the plants and generators by year; the ten largest plants; the mix at every share of solar |
| Export | Save the Hourly Output, Save the Hourly Wind and Output, Save the Suitable Land, Save the Distances, Save the Plants, Save the Hourly Series | The results of the tab, as CSV files, GeoTIFFs of the suitable land and of the distances, and GeoJSON files of the plants and generators |

## References

<a id="ref-Duf2020a"></a>Duffy, P. (2020). turbine-models: NLR Wind Turbine Power Curve Archive. [doi:10.11578/dc.20210112.1](https://doi.org/10.11578/dc.20210112.1)

<a id="ref-ECJRC2026a"></a>European Commission, Joint Research Centre (2026). PVGIS: Photovoltaic Geographical Information System, API Non-Interactive Service. [joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en)

<a id="ref-ESAA2022a"></a>European Space Agency and Airbus (2022). Copernicus DEM. [doi:10.5270/ESA-c5d3d65](https://doi.org/10.5270/ESA-c5d3d65)

<a id="ref-FH2012a"></a>Felzenszwalb, P. F. and Huttenlocher, D. P. (2012). Distance Transforms of Sampled Functions. *Theory of Computing*, 8(1), 415–428. [doi:10.4086/toc.2012.v008a019](https://doi.org/10.4086/toc.2012.v008a019)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-JCKGB2020a"></a>Jurasz, J., Canales, F. A., Kies, A., Guezgouz, M. and Beluco, A. (2020). A Review on the Complementarity of Renewable Energy Sources: Concept, Metrics, Application and Future Research Directions. *Solar Energy*, 195, 703–724. [doi:10.1016/j.solener.2019.11.087](https://doi.org/10.1016/j.solener.2019.11.087)

<a id="ref-JHMG1978a"></a>Justus, C. G., Hargraves, W. R., Mikhail, A. and Graber, D. (1978). Methods for Estimating Wind Speed Frequency Distributions. *Journal of Applied Meteorology*, 17(3), 350–353. [doi:10.1175/1520-0450(1978)017<0350:mfewsf>2.0.co;2](https://doi.org/10.1175/1520-0450(1978)017<0350:mfewsf>2.0.co;2)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-OSMF2026b"></a>OpenStreetMap Foundation (2026). Copyright and License. [www.openstreetmap.org/copyright](https://www.openstreetmap.org/copyright)

<a id="ref-RNTSZ...2019a"></a>Ruiz, P., Nijs, W., Tarvydas, D., Sgobbi, A., Zucker, A., Pilli, R., Jonsson, R., Camia, A., Thiel, C., Hoyer-Klick, C., Dalla Longa, F., Kober, T., Badger, J., Volker, P., Elbersen, B. S., Brosowski, A. and Thrän, D. (2019). ENSPRESO - An Open, EU-28 Wide, Transparent and Coherent Database of Wind, Solar and Biomass Energy Potentials. *Energy Strategy Reviews*, 26, 100379. [doi:10.1016/j.esr.2019.100379](https://doi.org/10.1016/j.esr.2019.100379)

<a id="ref-SL2000a"></a>Seguro, J. V. and Lambert, T. W. (2000). Modern Estimation of the Parameters of the Weibull Wind Speed Distribution for Wind Energy Analysis. *Journal of Wind Engineering and Industrial Aerodynamics*, 85(1), 75–84. [doi:10.1016/s0167-6105(99)00122-1](https://doi.org/10.1016/s0167-6105(99)00122-1)

<a id="ref-ZVDDB...2022a"></a>Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F. and Arino, O. (2022). ESA WorldCover 10 m 2021 v200. [doi:10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221)

## See Also
- [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Solar Yield](solar-yield.md) · [Wind Resource](wind-resource.md) · [Suitable Land](suitable-land.md) · [Distance to the Grid](grid-distance.md) · [Existing Plants](existing-plants.md) · [Complementarity](complementarity.md)
