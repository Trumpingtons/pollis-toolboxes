# Natural Hazards — Factsheet

**Natural Hazards** computes, from open data that needs no account, six views of the hazards of a place: the area MODIS saw burned each month ([Giglio et al. (2018)](#ref-GBRHJ2018a)) and the burn severity of a fire from Sentinel-2 ([Key and Benson (2006)](#ref-KB2006a)); the annual peaks of a river from GloFAS ([Harrigan et al. (2020)](#ref-HZAPS...2020a)) and their return periods by L-moments ([Hosking (1990)](#ref-Hos1990a)); the earthquakes of an FDSN catalogue ([International Federation of Digital Seismograph Networks (2026)](#ref-IFDSN2026a)), their b-value ([Marzocchi and Sandri (2003)](#ref-MS2003a)) and the decay of their aftershocks ([Ogata (1983)](#ref-Oga1983a)); the indices of extreme temperature of the ETCCDI ([Zhang et al. (2011)](#ref-ZAHJK...2011a)) from ERA5 ([Hersbach et al. (2020)](#ref-HBBHH...2020a)); the tropical storms of IBTrACS ([Knapp et al. (2010)](#ref-KKLDN2010a)) that passed near a place; and the landslides of NASA's Global Landslide Catalog ([Kirschbaum et al. (2010)](#ref-KAHLL2010a)) with the rain before them.

| Item | Natural Hazards panel |
|---|---|
| **Purpose** | How much land burns each year and how severely; how large the annual peak of a river is likely to be once in 10, 50 or 100 years; how many earthquakes of each magnitude a region has and how their aftershocks decay; how hot days, warm nights, frost and spells of heat and cold have changed; which tropical storms passed near a place and how strong they were; when landslides happened and how much rain fell before them |
| **Input** | A place by Longitude and Latitude for every tab; a Radius for Wildfire, Earthquakes, Tropical Storms and Landslides; From and To for every tab but Landslides; Year Starts In for River Floods; the Catalogue and the Smallest Magnitude for Earthquakes; the Basin for Tropical Storms |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`burned_area`, `burn_severity`, `glofas_discharge`, `annual_maxima`, `lmoments`, `gumbel_fit`, `gev_fit`, `return_level`, `return_period`, `empirical_return_period`, `fdsn_events`, `completeness_magnitude`, `b_value`, `omori_fit`, `era5_daily`, `calendar_percentile`, `spells`, `climate_indices`, `ibtracs`, `saffir_simpson`, `storms_near`, `landslide_catalog`, `era5_before`, `rain_event`, `power_threshold`, `frequency_ratio`, `copernicus_dem`, `terrain_slope`, `mann_kendall`, `sens_slope`, `cell_polygons`, `geojson`), [ArchGDAL.jl](https://github.com/yeesian/ArchGDAL.jl), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl) |
| **Tabs** | Wildfire; River Floods; Earthquakes; Extreme Heat and Frost; Tropical Storms; Landslides |
| **Account** | None |
| **Examples** | Evros, in the north-east of Greece, near the Dadia forest, for Wildfire; the Ahr, in the Rhineland-Palatinate, Germany, for River Floods; between Norcia and Amatrice, in central Italy, from 24 August 2016 to 23 August 2017, for Earthquakes; Córdoba, in the valley of the Guadalquivir, Andalusia, for Extreme Heat and Frost; Beira, on the coast of Mozambique, for Tropical Storms; Idukki, in the Western Ghats of Kerala, India, for Landslides |

## What Each Tab of Natural Hazards Computes

| Tab | Data | Computation | Result |
|---|---|---|---|
| Wildfire | MODIS's monthly burned area, MCD64A1 version 6.1, through the Planetary Computer | The hectares burned in each year and month within a square, the land burned once or more, and the year that burned most | `fires`, `burned_ha`, `fire_months`, `times_burned`, `worst_year` |
| River Floods | GloFAS's daily discharge, version 4, through Open-Meteo's Flood API | The largest daily discharge of each year, the Gumbel and GEV distributions by L-moments, their return levels, and the return period of the largest peaks | `flow`, `peaks`, `gumbel`, `gev`, table `discharge` |
| Earthquakes | The events of INGV, USGS ComCat or the EMSC's Seismic Portal, through their FDSN event services | The events of each magnitude, the magnitude of completeness by maximum curvature, the b-value by maximum likelihood, the depths and the largest events | `quakes`, `quake_completeness`, `gutenberg`, `largest`, table `events` |
| Extreme Heat and Frost | ERA5's daily highest and lowest temperature, through Open-Meteo's Historical Weather API | Summer days, tropical nights, frost days, ice days, TXx, TNn and the warm and cold spell duration indices of each year, the first and last years compared, and return levels of TXx and TNn | `temperature`, `indices`, `hottest_fit`, `coldest_fit`, table `temperature` |
| Tropical Storms | IBTrACS's best tracks of a basin, version 4 | The storms whose track passed within the Radius, their closest approach, strongest wind and Saffir-Simpson category there, and the storms of each category a season | `storms`, `storm_count`, tables `tracks`, `storms` |
| Landslides | NASA's Global Landslide Catalog; ERA5's daily rain at each landslide | The landslides within the Radius by trigger, kind, accuracy and month, and the rain of the day and of the 3, 10 and 30 days before each | `slides`, `rain_sums`, tables `landslides`, `rain_before` |

## Files Kept in the Folder of Natural Hazards

The panel keeps its downloads in the folder hazards of the Folder: the windows of MODIS's Burn_Date of each month as GeoTIFFs in the folder modis, the scenes of Sentinel-2 read for Burn Severity in the folder sentinel2, the answers of Open-Meteo's Flood API in the folder glofas, the answers of the FDSN event services, a file for each year or part of a year, in the folder fdsn, ERA5's days from Open-Meteo in the folder era5, the CSV file of a basin of IBTrACS in the folder ibtracs, the CSV file of NASA's catalogue in the folder landslides, and the tiles of the Copernicus DEM in the folder dem. Each is downloaded once for a place and its settings; the events of the current year are kept under the day's date, so that a later day asks for them again. The Export Next Steps write their files in the folder hazards.

## Attribution of the Data of Natural Hazards

MODIS's burned area MCD64A1 is distributed by NASA's Land Processes Distributed Active Archive Center ([Giglio et al. (2021)](#ref-GJBR2021a)) and read from Microsoft's Planetary Computer ([Microsoft (2026)](#ref-Mic2026a)); the Sentinel-2 scenes come from Element 84's Earth Search ([Element 84 (2026)](#ref-E2026a)). GloFAS, the Global Flood Awareness System ([Alfieri et al. (2013)](#ref-ABDKM...2013a)), is read through Open-Meteo's Flood API ([Open-Meteo (2026)](#ref-Ope2026c)). The events come from INGV's ISIDe ([ISIDe Working Group (2007)](#ref-IWG2007a)), the U.S. Geological Survey's ComCat ([U.S. Geological Survey (2017)](#ref-USGS2017a)) or the EMSC, whose data are under CC BY 4.0 ([European-Mediterranean Seismological Centre (2026)](#ref-EMSC2026a)). ERA5 is produced by ECMWF within the Copernicus Climate Change Service ([Hersbach et al. (2020)](#ref-HBBHH...2020a)) and read through Open-Meteo ([Open-Meteo (2026)](#ref-Ope2026b); [Zippenfenig (2024)](#ref-Zip2024a)). IBTrACS is distributed by NOAA's National Centers for Environmental Information ([Knapp et al. (2019)](#ref-KDKKS2019a)), and the Global Landslide Catalog by NASA's Goddard Space Flight Center ([NASA Goddard Space Flight Center (2026)](#ref-NASA2026c)). The Copernicus DEM is provided by the European Space Agency and Airbus ([European Space Agency and Airbus (2022)](#ref-ESAA2022a)).

## What the Next Steps of Natural Hazards Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Burned Area by Year, Burned Area on the Map, Annual Peaks by Year, The Fits Against the Peaks, Frequency and Magnitude, Events on the Map, The Hottest Day and the Coldest Night by Year, Days of Heat and Frost by Year, Tracks on the Map, Storms by Month, Landslides on the Map, Rain on the Days Before | The hectares burned each year; the cells burned, by the last year they burned, on a map; the annual peaks with the 10-year and 100-year levels; the peaks at Gringorten's plotting positions beside the Gumbel and GEV fits; the events of each magnitude or more beside the Gutenberg-Richter line; the events of M 3 or more on a map; TXx and TNn by year; the counts of hot and frosty days by year; the tracks on a map; the storms by month; the landslides on a map; the daily rain on the 30 days before the landslides |
| Diagnose | Months MODIS Could Not Map, Trend in the Annual Peaks, Month of the Annual Peaks, The b-Value Through Time, Trends of the Indices, The Winds of the WMO and of the United States, Rain Events Cut by the Window | The cells MODIS could not map each month and the months the catalogue lacks; the Mann-Kendall test and Sen's slope of the peaks; the month of each peak and their L-skewness; the magnitude of completeness and the b-value of windows of 2,000 events; the trend of each index by decade; the two winds of each storm; the rain event before each landslide, and those that began before the 60 days read |
| Interpret | Burn Severity of the Largest Year, How Often the Same Land Burned, The Largest Flood Day by Day, Aftershocks of the Largest Event, Events per Day, The Longest Warm Spells, Return Levels Then and Now, Storms per Decade, The Strongest Storm Near the Place, A Rainfall Threshold, Slopes of the Landslides | The dNBR of the year that burned most, by Key and Benson's levels; the land burned once, twice and more, and the years between two fires; the discharge around the largest peak; the modified Omori law after the largest event; the events of each day; the ten longest warm spells; the return levels of the first and last 30 years; the storms of each decade; the track of the strongest storm; the rainfall threshold of the events before the landslides; the frequency ratio of classes of slope |
| Export | Save the Burned Cells, Save the Annual Peaks, Save the Events, Save the Indices, Save the Storms, Save the Landslides with Their Rain | The results of the tab, as CSV files |

## References

<a id="ref-ABDKM...2013a"></a>Alfieri, L., Burek, P., Dutra, E., Krzeminski, B., Muraro, D., Thielen, J. and Pappenberger, F. (2013). GloFAS – Global Ensemble Streamflow Forecasting and Flood Early Warning. *Hydrology and Earth System Sciences*, 17(3), 1161–1175. [doi:10.5194/hess-17-1161-2013](https://doi.org/10.5194/hess-17-1161-2013)

<a id="ref-E2026a"></a>Element 84 (2026). Earth Search: Sentinel-2 Level-2A. [element84.com/earth-search](https://element84.com/earth-search/)

<a id="ref-ESAA2022a"></a>European Space Agency and Airbus (2022). Copernicus DEM. [doi:10.5270/ESA-c5d3d65](https://doi.org/10.5270/ESA-c5d3d65)

<a id="ref-EMSC2026a"></a>European-Mediterranean Seismological Centre (2026). Seismic Portal: FDSN Event Web Service. [www.seismicportal.eu/fdsn-wsevent.html](https://www.seismicportal.eu/fdsn-wsevent.html)

<a id="ref-GBRHJ2018a"></a>Giglio, L., Boschetti, L., Roy, D. P., Humber, M. L. and Justice, C. O. (2018). The Collection 6 MODIS Burned Area Mapping Algorithm and Product. *Remote Sensing of Environment*, 217, 72–85. [doi:10.1016/j.rse.2018.08.005](https://doi.org/10.1016/j.rse.2018.08.005)

<a id="ref-GJBR2021a"></a>Giglio, L., Justice, C., Boschetti, L. and Roy, D. (2021). MODIS/Terra+Aqua Burned Area Monthly L3 Global 500m SIN Grid V061. [doi:10.5067/modis/mcd64a1.061](https://doi.org/10.5067/modis/mcd64a1.061)

<a id="ref-HZAPS...2020a"></a>Harrigan, S., Zsoter, E., Alfieri, L., Prudhomme, C., Salamon, P., Wetterhall, F., Barnard, C., Cloke, H. and Pappenberger, F. (2020). GloFAS-ERA5 Operational Global River Discharge Reanalysis 1979–Present. *Earth System Science Data*, 12(3), 2043–2060. [doi:10.5194/essd-12-2043-2020](https://doi.org/10.5194/essd-12-2043-2020)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-Hos1990a"></a>Hosking, J. R. M. (1990). L-Moments: Analysis and Estimation of Distributions Using Linear Combinations of Order Statistics. *Journal of the Royal Statistical Society: Series B (Methodological)*, 52(1), 105–124. [doi:10.1111/j.2517-6161.1990.tb01775.x](https://doi.org/10.1111/j.2517-6161.1990.tb01775.x)

<a id="ref-IFDSN2026a"></a>International Federation of Digital Seismograph Networks (2026). FDSN Web Services. [www.fdsn.org/webservices](https://www.fdsn.org/webservices/)

<a id="ref-IWG2007a"></a>ISIDe Working Group (2007). Italian Seismological Instrumental and Parametric Database (ISIDe). [doi:10.13127/iside](https://doi.org/10.13127/iside)

<a id="ref-KB2006a"></a>Key, C. H. and Benson, N. C. (2006). *Landscape Assessment (LA): Sampling and Analysis Methods*. RMRS-GTR-164-CD. Fort Collins, CO: USDA Forest Service, Rocky Mountain Research Station. [research.fs.usda.gov/treesearch/24066](https://research.fs.usda.gov/treesearch/24066)

<a id="ref-KAHLL2010a"></a>Kirschbaum, D. B., Adler, R., Hong, Y., Hill, S. and Lerner-Lam, A. (2010). A Global Landslide Catalog for Hazard Applications: Method, Results, and Limitations. *Natural Hazards*, 52(3), 561–575. [doi:10.1007/s11069-009-9401-4](https://doi.org/10.1007/s11069-009-9401-4)

<a id="ref-KDKKS2019a"></a>Knapp, K. R., Diamond, H. J., Kossin, J. P., Kruk, M. C. and Schreck, C. J. (2019). International Best Track Archive for Climate Stewardship (IBTrACS) Project, Version 4. [doi:10.25921/82ty-9e16](https://doi.org/10.25921/82ty-9e16)

<a id="ref-KKLDN2010a"></a>Knapp, K. R., Kruk, M. C., Levinson, D. H., Diamond, H. J. and Neumann, C. J. (2010). The International Best Track Archive for Climate Stewardship (IBTrACS): Unifying Tropical Cyclone Data. *Bulletin of the American Meteorological Society*, 91(3), 363–376. [doi:10.1175/2009bams2755.1](https://doi.org/10.1175/2009bams2755.1)

<a id="ref-MS2003a"></a>Marzocchi, W. and Sandri, L. (2003). A Review and New Insights on the Estimation of the b-Value and Its Uncertainty. *Annals of Geophysics*, 46(6), 1271–1282. [doi:10.4401/ag-3472](https://doi.org/10.4401/ag-3472)

<a id="ref-Mic2026a"></a>Microsoft (2026). Planetary Computer: MODIS Burned Area Monthly. [planetarycomputer.microsoft.com/dataset/modis-64A1-061](https://planetarycomputer.microsoft.com/dataset/modis-64A1-061)

<a id="ref-NASA2026c"></a>NASA Goddard Space Flight Center (2026). Global Landslide Catalog Export. [catalog.data.gov/dataset/global-landslide-catalog-export](https://catalog.data.gov/dataset/global-landslide-catalog-export)

<a id="ref-Oga1983a"></a>Ogata, Y. (1983). Estimation of the Parameters in the Modified Omori Formula for Aftershock Frequencies by the Maximum Likelihood Procedure. *Journal of Physics of the Earth*, 31(2), 115–124. [doi:10.4294/jpe1952.31.115](https://doi.org/10.4294/jpe1952.31.115)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-Ope2026c"></a>Open-Meteo (2026). Flood API. [open-meteo.com/en/docs/flood-api](https://open-meteo.com/en/docs/flood-api)

<a id="ref-USGS2017a"></a>U.S. Geological Survey (2017). Advanced National Seismic System (ANSS) Comprehensive Catalog. [doi:10.5066/f7ms3qzh](https://doi.org/10.5066/f7ms3qzh)

<a id="ref-ZAHJK...2011a"></a>Zhang, X., Alexander, L., Hegerl, G. C., Jones, P., Klein Tank, A., Peterson, T. C., Trewin, B. and Zwiers, F. W. (2011). Indices for monitoring changes in extremes based on daily temperature and precipitation data. *WIREs Climate Change*, 2(6), 851–870. [doi:10.1002/wcc.147](https://doi.org/10.1002/wcc.147)

<a id="ref-Zip2024a"></a>Zippenfenig, P. (2024). Open-Meteo.com Weather API. [doi:10.5281/zenodo.7970649](https://doi.org/10.5281/zenodo.7970649)

## See Also
- [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Wildfire](wildfire.md) · [River Floods](river-floods.md) · [Earthquakes](earthquakes.md) · [Extreme Temperature](extreme-temperature.md) · [Tropical Storms](tropical-storms.md) · [Landslides](landslides.md)
