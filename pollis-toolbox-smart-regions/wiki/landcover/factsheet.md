# Land Cover Change — Factsheet

**Land Cover Change** computes, from open data that needs no account, six views of how the land of a place changed: the hectares of each class in Impact Observatory's annual maps of 10 m from Sentinel-2 ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)) and each class's gain, loss, net change and swap ([Pontius, Shusas and McEachern (2004)](#ref-PSM2004a)); the forest lost each year in Hansen's Global Forest Change ([Hansen et al. (2013)](#ref-HPMHT...2013a)); the changes of CORINE Land Cover in Europe ([European Environment Agency (2019)](#ref-EEA2019a)); the fragmentation of a forest by landscape metrics ([McGarigal and Marks (1995)](#ref-MM1995a)) and the effective mesh size ([Jaeger (2000)](#ref-Jae2000a)); the change of the NDVI ([Tucker (1979)](#ref-Tuc1979a)) between the same months of two years of Sentinel-2; and the agreement of two maps of the same year ([Pontius and Millones (2011)](#ref-PM2011a)).

| Item | Land Cover Change panel |
|---|---|
| **Purpose** | How much of each class of land cover a place has each year and how much each gained, lost and swapped; how much forest a place had in 2000 and lost in each year since; what the land of a European place changed from and to since 1990, and how much was taken by artificial surfaces; whether a forest was broken into more and smaller patches; where vegetation appeared or disappeared between two seasons; and how far two maps of the same year agree |
| **Input** | A place by Longitude and Latitude, with a Radius, for every tab; for Land Cover Accounts the From and To; for Forest Loss the Canopy Cover; for CORINE Land Cover Flows the Period; for Forest Fragmentation the Canopy Cover and Compare With; for Recent Change the First Year, Second Year, From Month, To Month, Vegetated NDVI and Change of NDVI; for Map Agreement the Year |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`land_cover`, `forest_change`, `corine`, `corine_changes`, `season_ndvi`, `cross_tabulation`, `change_components`, `map_agreement`, `recoded`, `patches`, `landscape_metrics`, `cell_polygons`, `around`), [ArchGDAL.jl](https://github.com/yeesian/ArchGDAL.jl), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl) |
| **Tabs** | Land Cover Accounts; Forest Loss; CORINE Land Cover Flows; Forest Fragmentation; Recent Change; Map Agreement |
| **Account** | None |
| **Examples** | Sinop, on the soy frontier of Mato Grosso, Brazil, for Land Cover Accounts; the Landes forest of Gascony, France, felled by storm Klaus in 2009 and burnt at Landiras in 2022, for Forest Loss; the Campo de Dalías, west of Almería, Spain, for CORINE Land Cover Flows; Riau, east of Pekanbaru in Sumatra, Indonesia, for Forest Fragmentation; East Owainat, in Egypt's Western Desert, for Recent Change; Nakuru, in Kenya's Rift Valley, for Map Agreement |

## What Each Tab of Land Cover Change Computes

| Tab | Data | Computation | Result |
|---|---|---|---|
| Land Cover Accounts | Impact Observatory's annual maps of 10 m, 2017 to 2023, from the Planetary Computer | The hectares of each class each year, the cross-tabulation of the first and last years, and each class's persistence, gain, loss, net change and swap | `yearly_maps`, `change_table`, `components` |
| Forest Loss | Hansen's Global Forest Change, version 1.12: canopy cover of 2000, year of loss to 2024, gain of 2000 to 2012 | The forest of 2000 at the Canopy Cover, the hectares of it lost each year and since 2001, and the gain | `forest_layers`, `forest_2000`, `lost_ha` |
| CORINE Land Cover Flows | The European Environment Agency's layers of CORINE Land Cover of 1990 and 2018 and of its changes of 1990–2000, 2000–2006, 2006–2012 and 2012–2018 | The hectares of each class of the first level in 1990 and 2018; the hectares changed in each period, those taken by artificial surfaces and the changes within and between agriculture and forests; the largest changes of the Period | tables `clc_1990`, `clc_2018`, `clc_changes` |
| Forest Fragmentation | Hansen's Global Forest Change | The forest of 2000 and of the later year, its patches by eight neighbours, their mean area, the largest patch index, the edge density and the effective mesh size | `forest_start`, `forest_end`, `metrics_start`, `metrics_end` |
| Recent Change | Sentinel-2 Level-2A scenes of the months of both years, from Earth Search | The median NDVI of each cell of 10 m over the days it was seen clearly, the hectares vegetated in each season, and those that greened or lost vegetation | `season_before`, `season_after`, `ndvi_difference` |
| Map Agreement | Impact Observatory's and ESA WorldCover's maps of the Year | Both maps on eight common classes, their cross-tabulation, the agreement and the disagreement of quantity and of allocation | `two_maps`, `measures` |

## Files Kept in the Folder of Land Cover Change

The panel keeps its downloads in the folder landcover of the Folder: the window of each map on the grid of the place, read over the internet from the Cloud-Optimised GeoTIFFs of Impact Observatory, ESA WorldCover and Global Forest Change, as a GeoTIFF for each product, year and place; the answers of the European Environment Agency's map services in the folder corine; and the scenes found and the NDVI of each season in the folder sentinel2. The first run of Recent Change reads every scene of the months, two to four minutes for a Radius of 5 km. The Export Next Steps write their files in the folder landcover.

## Attribution of the Data of Land Cover Change

Impact Observatory's maps are available under a Creative Commons BY-4.0 licence ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)), ESA WorldCover under CC BY 4.0 ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)), and Global Forest Change under the Creative Commons Attribution 4.0 International License, with the credit "Source: Hansen/UMD/Google/USGS/NASA" when the data are displayed ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). CORINE Land Cover is produced within the Copernicus Land Monitoring Service and coordinated by the European Environment Agency ([European Environment Agency (2019)](#ref-EEA2019a)), and the Sentinel-2 scenes are read from Earth Search ([Element 84 (2026)](#ref-E2026a)).

## What the Next Steps of Land Cover Change Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Area by Class Year by Year, Changes on the Map, Loss Year by Year, Loss on the Map, Changes by What the Land Became, Forest Then and Now, Patches by Size, NDVI Change on the Map, NDVI of the Two Seasons, Where the Maps Disagree, Class Areas in the Two Maps | The hectares of each class each year; the cells that changed class, by their most common transition, on a map; the forest lost each year; the forest lost by its year on a map; the CORINE changes of each period by what the land became; the changed polygons of the Period on a map; the forest of 2000 standing or lost on a map; the patches by size; the cells that greened or lost vegetation on a map; the hectares at each NDVI in the two seasons; the cells the two maps class differently on a map; the hectares of each class in each map |
| Diagnose | Changes That Come and Go, Cells Without a Class, Forest by Canopy Threshold, Changes by Size, Patches at the Edge of the Square, Scenes and Clear Views, Cross-Tabulation of the Two Maps | The cells by the number of times their class changed, and those that came back to their class; the cells without data or under clouds; the forest and its loss at canopy covers of 10% to 75%; the CORINE changes by size; the patches cut by the edge of the square; the scenes of each day with their tile and cloud, and the days each cell was seen clearly; the full cross-tabulation of the two maps |
| Interpret | Change Year by Year, Loss by Period, Land Take by What Was Taken, Measures Every Five Years, What Was There Before, Disagreement by Class | The change between each year and the next; the loss of each five years as a yearly share of the forest left; the classes taken by artificial surfaces and those they became; the landscape metrics every five years; the class in Impact Observatory's map of the cells that changed; each class's share of the disagreement |
| Export | Save the Accounts, Save the Loss, Save the Changes, Save the Measures, Save the Change of NDVI, Save the Cross-Tabulation | The results of the tab, as CSV files, a GeoJSON file of the CORINE changes, and a GeoTIFF of the NDVI of the two seasons and its change |

## References

<a id="ref-E2026a"></a>Element 84 (2026). Earth Search: Sentinel-2 Level-2A. [element84.com/earth-search](https://element84.com/earth-search/)

<a id="ref-EEA2019a"></a>European Environment Agency (2019). CORINE Land Cover 2018 (vector), Europe, 6-yearly - version 2020_20u1, May 2020. [doi:10.2909/71c95a07-e296-44fc-b22b-415f42acfdf0](https://doi.org/10.2909/71c95a07-e296-44fc-b22b-415f42acfdf0)

<a id="ref-Glo2025a"></a>Global Land Analysis and Discovery laboratory, University of Maryland (2025). Global Forest Change 2000-2024, Version 1.12: Data Download. [storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html](https://storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html)

<a id="ref-HPMHT...2013a"></a>Hansen, M. C., Potapov, P. V., Moore, R., Hancher, M., Turubanova, S. A., Tyukavina, A., Thau, D., Stehman, S. V., Goetz, S. J., Loveland, T. R., Kommareddy, A., Egorov, A., Chini, L., Justice, C. O. and Townshend, J. R. G. (2013). High-Resolution Global Maps of 21st-Century Forest Cover Change. *Science*, 342(6160), 850–853. [doi:10.1126/science.1244693](https://doi.org/10.1126/science.1244693)

<a id="ref-IME2026a"></a>Impact Observatory, Microsoft and Esri (2026). 10m Annual Land Use Land Cover (9-class) V2. [planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02)

<a id="ref-Jae2000a"></a>Jaeger, J. A. G. (2000). Landscape Division, Splitting Index, and Effective Mesh Size: New Measures of Landscape Fragmentation. *Landscape Ecology*, 15(2), 115–130. [doi:10.1023/a:1008129329289](https://doi.org/10.1023/a:1008129329289)

<a id="ref-MM1995a"></a>McGarigal, K. and Marks, B. J. (1995). *FRAGSTATS: Spatial Pattern Analysis Program for Quantifying Landscape Structure*. General Technical Report PNW-GTR-351. Portland, OR: U.S. Department of Agriculture, Forest Service, Pacific Northwest Research Station. [doi:10.2737/pnw-gtr-351](https://doi.org/10.2737/pnw-gtr-351)

<a id="ref-PM2011a"></a>Pontius, R. G. and Millones, M. (2011). Death to Kappa: Birth of Quantity Disagreement and Allocation Disagreement for Accuracy Assessment. *International Journal of Remote Sensing*, 32(15), 4407–4429. [doi:10.1080/01431161.2011.552923](https://doi.org/10.1080/01431161.2011.552923)

<a id="ref-PSM2004a"></a>Pontius, R. G., Shusas, E. and McEachern, M. (2004). Detecting Important Categorical Land Changes While Accounting for Persistence. *Agriculture, Ecosystems & Environment*, 101(2-3), 251–268. [doi:10.1016/j.agee.2003.09.008](https://doi.org/10.1016/j.agee.2003.09.008)

<a id="ref-Tuc1979a"></a>Tucker, C. J. (1979). Red and photographic infrared linear combinations for monitoring vegetation. *Remote Sensing of Environment*, 8(2), 127–150. [doi:10.1016/0034-4257(79)90013-0](https://doi.org/10.1016/0034-4257(79)90013-0)

<a id="ref-ZVDDB...2022a"></a>Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F. and Arino, O. (2022). ESA WorldCover 10 m 2021 v200. [doi:10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221)

## See Also
- [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Land Cover Accounts](land-cover-accounts.md) · [Forest Loss](forest-loss.md) · [CORINE Land Cover Flows](corine-flows.md) · [Landscape Metrics](landscape-metrics.md) · [Recent Change](recent-change.md) · [Map Agreement](map-agreement.md)
