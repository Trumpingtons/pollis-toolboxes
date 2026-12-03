# Precision Agriculture — Factsheet

**Precision Agriculture** computes, from open data that needs no account, six views of farmland and of a field within it: the parcels that France's farmers declared in a year, from the Registre parcellaire graphique ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)); the crops grown on the same land from year to year; the vigour of a field's cells of 10 m through a season, from Sentinel-2 Level-2A scenes of Earth Search ([Element 84 (2026)](#ref-E2026a)); management zones within the field by fuzzy c-means ([Bezdek, Ehrlich and Full (1984)](#ref-BEF1984a)); the degree-days, rain, frost and heat of the season from the ERA5 reanalysis ([Hersbach et al. (2020)](#ref-HBBHH...2020a)); and the soil under the field from SoilGrids ([Poggio et al. (2021)](#ref-PSBHK...2021a)).

| Item | Precision Agriculture panel |
|---|---|
| **Purpose** | Which crops are grown around a place and in parcels of what size, which crop follows which, how a field's vigour grew and fell through a season, which parts of the field behave alike, how the season's weather compared with 1991 to 2020, and what soil lies under the field |
| **Input** | A place by Longitude and Latitude; for Crop Parcels a Year and a Radius; for Crop Rotation a From Year, a To Year, a Radius and a Spacing; for Crop Vigour and Management Zones a season From and To, a Scene Cloud and a Clear Share, and for Management Zones the number of Zones; for Growing Season the Sowing and Harvest dates, a Base temperature and a Method |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`rpg_parcels`, `crop_sequences`, `crop_transitions`, `rotation_measures`, `sentinel2_scenes`, `field_pixels`, `fuzzy_zones`, `era5_daily`, `degree_days`, `soilgrids`, `texture_class`, `around`, `columns_table`), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl), [ArchGDAL.jl](https://github.com/yeesian/ArchGDAL.jl) |
| **Tabs** | Crop Parcels; Crop Rotation; Crop Vigour; Management Zones; Growing Season; Soil of the Field |
| **Account** | None |
| **Examples** | A field of the Beauce near Voves, France, in every tab: the place 1.6827, 48.2278; the season of March to July 2022 for Crop Vigour and Management Zones, and the winter wheat season from 15 October 2021 to 15 July 2022 for Growing Season |

## What Each Tab of Precision Agriculture Computes

| Tab | Data | Computation | Table |
|---|---|---|---|
| Crop Parcels | The parcels of the Registre parcellaire graphique of a Year within the Radius of the place, from the WFS of IGN's Géoplateforme | The parcels, land and median size of each group of crops, the ten crops with the most land, and the parcel at the place | `parcels` |
| Crop Rotation | The parcels of every year from the From Year to the To Year | The group of crops at each point of a grid in each year, how often each group followed each other, and the number of groups, changes and repeats of each point | `parcels` |
| Crop Vigour | The Sentinel-2 Level-2A scenes of the season over the field, the parcel declared at the place in the season's year | The NDVI and the red-edge index of the field's cells of 10 m at every date on which the Clear Share of the field is seen clearly | `parcels`, `scenes` |
| Management Zones | The same scenes and field | Fuzzy c-means on the NDVI of the cells clear on every date, for 2 to 6 zones, with the sharing of membership and the entropy of each partition | `parcels`, `scenes` |
| Growing Season | ERA5's daily highest and lowest temperature and rain at the place, through Open-Meteo, from 1990 to the Harvest | The degree-days, rain, frost days and days of 30 °C or more of each month of the season, beside the same days of each year from 1991 to 2020 | `weather` |
| Soil of the Field | SoilGrids 2.0 at six depths down to 2 m over the box of the parcel declared at the place in 2024 | The mean, lowest and highest of the cells' predicted means and their 5% and 95% quantiles for clay, sand, silt, organic carbon, pH, bulk density, cation exchange capacity and nitrogen, and the texture class of each depth | `parcels`, `soil` |

## Files Kept in the Folder of Precision Agriculture

The panel keeps its downloads in the folder agriculture of the Folder. The pages of the WFS of each year and box are kept as GeoJSON files, with the list of crop codes; the pages of the search of Earth Search are kept in the folder scenes, and the classes and reflectances of the field's cells in each scene in the folder cells, a CSV file for each scene, field and set of bands, so a second run reads no image again. ERA5's daily weather is kept as a CSV file for each place and period, and the GeoTIFFs of SoilGrids in the folder soilgrids. The Export Next Steps write their files in the folder agriculture.

## What the Next Steps of Precision Agriculture Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Crop Map, Groups of Crops, Changes of Crop, Diversity Map, Vigour Through the Season, NDVI Map at the Peak, Zone Map, Zones Through the Season, Degree-Days Against the Normal, Rain Against the Normal, Texture by Depth | The parcels coloured by group; the land of each group; the share of each group followed by each other; the number of groups of each point; the NDVI, its 10th and 90th percentiles and the red-edge index by date; the NDVI of each cell at the peak; the zone of each cell; the NDVI of each zone by date; the cumulated degree-days and rain against the normal; clay, silt and sand by depth |
| Diagnose | Parcel Sizes, Years Without a Crop, Clear Cells of Each Scene, Cells Between Zones, Days Without Data, Uncertainty of the Predictions | The parcels and land by size, and those crossing the edge; the points by the years with a crop; each scene's cloud, the field's clear share and whether it was used; the cells of low membership; the days missing; every property and depth with its quantiles |
| Interpret | Largest Parcels, Crops That Follow Themselves, Weak Cells at the Peak, Choosing the Number of Zones, When the Sums Were Reached, Texture Class of Each Cell | The fifteen largest parcels; the share of each group followed by itself; the cells below 90% of the median at the peak and those below the median through the season; the sharing and entropy for 2 to 6 zones; the dates of 500, 1000, 1500 and 2000 degree-days; the texture class of each cell of SoilGrids |
| Export | Save the Parcels, Save the Sequences, Save the Series, Save the Zones, Save the Season, Save the Soil | The tables and maps of the tab, as files |

## References

<a id="ref-BEF1984a"></a>Bezdek, J. C., Ehrlich, R. and Full, W. (1984). FCM: The fuzzy c-means clustering algorithm. *Computers &amp; Geosciences*, 10(2-3), 191–203. [doi:10.1016/0098-3004(84)90020-7](https://doi.org/10.1016/0098-3004(84)90020-7)

<a id="ref-E2026a"></a>Element 84 (2026). Earth Search: Sentinel-2 Level-2A. [element84.com/earth-search](https://element84.com/earth-search/)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-IGN2026c"></a>Institut national de l'information géographique et forestière (2026). Registre parcellaire graphique (RPG). [geoservices.ign.fr/rpg](https://geoservices.ign.fr/rpg)

<a id="ref-PSBHK...2021a"></a>Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E. and Rossiter, D. (2021). SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty. *SOIL*, 7(1), 217–240. [doi:10.5194/soil-7-217-2021](https://doi.org/10.5194/soil-7-217-2021)

## See Also
- [Overview](overview.md) · [Declared Parcels](declared-parcels.md) · [Crop Rotation](crop-rotation.md) · [Vegetation Indices](vegetation-indices.md) · [Management Zones](management-zones.md) · [Degree-Days and Soil](degree-days-and-soil.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
