# Natural Hazards — Diagnostics

## Months the Catalogue Lacks and Cells MODIS Could Not Map

MCD64A1 reserves special values for the cells it could not map and for water ([Giglio et al. (2021)](#ref-GJBR2021a)), and Collection 6 reduced the unmapped areas largely without removing them ([Giglio et al. (2018)](#ref-GBRHJ2018a)). The tab Wildfire of the panel Natural Hazards names the months of a tile the Planetary Computer's catalogue lacks, whose burned area is not counted; the Next Step Months MODIS Could Not Map gives the share of the square MODIS could not map in each month, where a fire would not be counted either.

## Small Fires and the Date of Burn

Of the burned cells of Collection 6 of MCD64A1, 44% were detected on the same day as an active fire and 68% within 2 days ([Giglio et al. (2018)](#ref-GBRHJ2018a)). The tab Wildfire of Natural Hazards counts a fire only in the cells of 500 m MODIS saw burned, so a fire smaller than a cell can be missed, and a fire at the turn of a month can be counted in either.

## Burn Severity Without the Field

Key and Benson's ranges of the dNBR are flexible and depend on the pair of scenes, and their method calibrates the dNBR with the Composite Burn Index rated in the field ([Key and Benson (2006)](#ref-KB2006a)). The Next Step Burn Severity of the Largest Year of the tab Wildfire of Natural Hazards applies the ranges with no field plots, to Sentinel-2's bands B8A and B12 in place of the Landsat bands they were defined on, and to the median of the clear scenes of 40 days on each side of the fires.

## A Model's Discharge, Not a Gauge

GloFAS gives a simulated river discharge, at 5 km, and Open-Meteo warns that, at that resolution, the closest river might not be selected correctly, and that varying the coordinates by 0.1° can help ([Open-Meteo (2026)](#ref-Ope2026c)). The tab River Floods of the panel Natural Hazards prints the centre of the cell of GloFAS it read, and leaves out the years without values on 90% of their days, which at some cells removes the first years; its peaks are the daily means of a model, which can differ from the peak a gauge on the river recorded.

## The Completeness of an Earthquake Catalogue

The minimum magnitude of complete reporting is strongly heterogeneous in space and can vary by one unit over less than 50 km ([Wiemer and Wyss (2000)](#ref-WW2000a)), and it changes in time, as for the Landers aftershock sequence ([Woessner and Wiemer (2005)](#ref-WW2005a)); the constant c of the modified Omori law is strongly influenced by the incomplete detection of small aftershocks early in a sequence ([Utsu, Ogata and Matsu'ura (1995)](#ref-UOM1995a)). The tab Earthquakes of the panel Natural Hazards takes one magnitude of completeness for the whole circle and the whole period, and the Next Step The b-Value Through Time shows how it changes.

## Two Catalogues of One Region

INGV's ISIDe locates the events of the Italian region with more than 500 stations of Italy's National Seismic Network and the contribution of other networks ([ISIDe Working Group (2007)](#ref-IWG2007a)), while ComCat gathers earthquake source parameters contributed by seismic networks around the world ([U.S. Geological Survey (2017)](#ref-USGS2017a)), and the EMSC serves its own catalogue ([European-Mediterranean Seismological Centre (2026)](#ref-EMSC2026a)). The tab Earthquakes of Natural Hazards counts the events and magnitudes of the Catalogue chosen, and gives their magnitude types, so the magnitude of completeness and the b-value of one region can differ from one Catalogue to another.

## A Reanalysis's Temperature and Rain

ERA5 has a horizontal resolution of 31 km ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), served by Open-Meteo on a grid of 0.25° ([Open-Meteo (2026)](#ref-Ope2026b)). The temperatures of the tab Extreme Heat and Frost and the rain of the tab Landslides of the panel Natural Hazards are those of a cell of ERA5's grid, not of a station: the hottest day in a valley or the rain on a hillside can differ from that of the cell.

## The Wind of a Storm, Not of a Place

The Saffir-Simpson category rests only on a hurricane's maximum sustained wind speed, and does not take into account storm surge, rainfall flooding and tornadoes ([National Hurricane Center (2026)](#ref-NHC2026a)). The tab Tropical Storms of the panel Natural Hazards gives the strongest wind of a storm within the Radius, near its centre, which a place on the edge of the Radius did not feel; the agencies of a basin also give winds averaged over different periods, which the Next Step The Winds of the WMO and of the United States puts side by side.

## A Catalogue from Reports

The Global Landslide Catalog, drawn from news reports and other sources, is a lower bound on the number of rainfall-triggered landslides ([Kirschbaum et al. (2010)](#ref-KAHLL2010a)), with reporting and cataloguing biases and under-reporting outside North America ([Kirschbaum, Stanley and Zhou (2015)](#ref-KSZ2015a)), and the export on data.nasa.gov was made once ([NASA Goddard Space Flight Center (2026)](#ref-NASA2026c)). The tab Landslides of the panel Natural Hazards counts only the landslides reported, at the place and date reported; the accuracy it gives says within how many km each was placed, and a rain event longer than the 60 days read is marked as cut and left out of A Rainfall Threshold.

## References

<a id="ref-EMSC2026a"></a>European-Mediterranean Seismological Centre (2026). Seismic Portal: FDSN Event Web Service. [www.seismicportal.eu/fdsn-wsevent.html](https://www.seismicportal.eu/fdsn-wsevent.html)

<a id="ref-GBRHJ2018a"></a>Giglio, L., Boschetti, L., Roy, D. P., Humber, M. L. and Justice, C. O. (2018). The Collection 6 MODIS Burned Area Mapping Algorithm and Product. *Remote Sensing of Environment*, 217, 72–85. [doi:10.1016/j.rse.2018.08.005](https://doi.org/10.1016/j.rse.2018.08.005)

<a id="ref-GJBR2021a"></a>Giglio, L., Justice, C., Boschetti, L. and Roy, D. (2021). MODIS/Terra+Aqua Burned Area Monthly L3 Global 500m SIN Grid V061. [doi:10.5067/modis/mcd64a1.061](https://doi.org/10.5067/modis/mcd64a1.061)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-IWG2007a"></a>ISIDe Working Group (2007). Italian Seismological Instrumental and Parametric Database (ISIDe). [doi:10.13127/iside](https://doi.org/10.13127/iside)

<a id="ref-KB2006a"></a>Key, C. H. and Benson, N. C. (2006). *Landscape Assessment (LA): Sampling and Analysis Methods*. RMRS-GTR-164-CD. Fort Collins, CO: USDA Forest Service, Rocky Mountain Research Station. [research.fs.usda.gov/treesearch/24066](https://research.fs.usda.gov/treesearch/24066)

<a id="ref-KAHLL2010a"></a>Kirschbaum, D. B., Adler, R., Hong, Y., Hill, S. and Lerner-Lam, A. (2010). A Global Landslide Catalog for Hazard Applications: Method, Results, and Limitations. *Natural Hazards*, 52(3), 561–575. [doi:10.1007/s11069-009-9401-4](https://doi.org/10.1007/s11069-009-9401-4)

<a id="ref-KSZ2015a"></a>Kirschbaum, D., Stanley, T. and Zhou, Y. (2015). Spatial and Temporal Analysis of a Global Landslide Catalog. *Geomorphology*, 249, 4–15. [doi:10.1016/j.geomorph.2015.03.016](https://doi.org/10.1016/j.geomorph.2015.03.016)

<a id="ref-NASA2026c"></a>NASA Goddard Space Flight Center (2026). Global Landslide Catalog Export. [catalog.data.gov/dataset/global-landslide-catalog-export](https://catalog.data.gov/dataset/global-landslide-catalog-export)

<a id="ref-NHC2026a"></a>National Hurricane Center (2026). Saffir-Simpson Hurricane Wind Scale. [www.nhc.noaa.gov/aboutsshws.php](https://www.nhc.noaa.gov/aboutsshws.php)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-Ope2026c"></a>Open-Meteo (2026). Flood API. [open-meteo.com/en/docs/flood-api](https://open-meteo.com/en/docs/flood-api)

<a id="ref-USGS2017a"></a>U.S. Geological Survey (2017). Advanced National Seismic System (ANSS) Comprehensive Catalog. [doi:10.5066/f7ms3qzh](https://doi.org/10.5066/f7ms3qzh)

<a id="ref-UOM1995a"></a>Utsu, T., Ogata, Y. and Matsu'ura, R. S. (1995). The Centenary of the Omori Formula for a Decay Law of Aftershock Activity. *Journal of Physics of the Earth*, 43(1), 1–33. [doi:10.4294/jpe1952.43.1](https://doi.org/10.4294/jpe1952.43.1)

<a id="ref-WW2000a"></a>Wiemer, S. and Wyss, M. (2000). Minimum Magnitude of Completeness in Earthquake Catalogs: Examples from Alaska, the Western United States, and Japan. *Bulletin of the Seismological Society of America*, 90(4), 859–869. [doi:10.1785/0119990114](https://doi.org/10.1785/0119990114)

<a id="ref-WW2005a"></a>Woessner, J. and Wiemer, S. (2005). Assessing the Quality of Earthquake Catalogues: Estimating the Magnitude of Completeness and Its Uncertainty. *Bulletin of the Seismological Society of America*, 95(2), 684–698. [doi:10.1785/0120040007](https://doi.org/10.1785/0120040007)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Decision Guide](decision-guide.md) · [Wildfire](wildfire.md) · [River Floods](river-floods.md) · [Earthquakes](earthquakes.md) · [Extreme Temperature](extreme-temperature.md) · [Tropical Storms](tropical-storms.md) · [Landslides](landslides.md)
