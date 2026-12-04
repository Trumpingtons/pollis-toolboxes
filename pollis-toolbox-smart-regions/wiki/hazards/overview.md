# Natural Hazards — Overview

## Six Hazards of a Place from Open Data

The panel Natural Hazards looks at a place through six hazards: fire, river floods, earthquakes, extreme heat and frost, tropical storms and landslides. Its six tabs, Wildfire, River Floods, Earthquakes, Extreme Heat and Frost, Tropical Storms and Landslides, read open data that needs no account: MODIS's burned area ([Giglio et al. (2018)](#ref-GBRHJ2018a)), GloFAS's river discharge ([Harrigan et al. (2020)](#ref-HZAPS...2020a)), the event catalogues of FDSN web services ([International Federation of Digital Seismograph Networks (2026)](#ref-IFDSN2026a)), ERA5 ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), IBTrACS ([Knapp et al. (2010)](#ref-KKLDN2010a)) and NASA's Global Landslide Catalog ([Kirschbaum et al. (2010)](#ref-KAHLL2010a)).

## Fire

The MODIS burned-area product MCD64A1 maps, on a global grid of 500 m, the day of the year on which each cell burned, from MODIS surface reflectance and active fire observations ([Giglio et al. (2021)](#ref-GJBR2021a)); its Collection 6 algorithm detects small burns better than the one before ([Giglio et al. (2018)](#ref-GBRHJ2018a)). The tab Wildfire of Natural Hazards counts the hectares that burned each month in a square around the place, and its Next Step Burn Severity measures how severely the year that burned most burned, by the differenced Normalized Burn Ratio ([Key and Benson (2006)](#ref-KB2006a)); the wiki Wildfire describes them.

## River Floods

GloFAS couples the runoff of the land surface model of ERA5 with the LISFLOOD hydrological and channel routing model to give a daily river discharge reanalysis on a global grid ([Harrigan et al. (2020)](#ref-HZAPS...2020a)). The tab River Floods of Natural Hazards takes the largest daily discharge of each year at a point of a river and fits the Gumbel and generalized extreme-value distributions to them by L-moments ([Hosking (1990)](#ref-Hos1990a); [Hosking, Wallis and Wood (1985)](#ref-HWW1985a)); the wiki River Floods describes it.

## Earthquakes

The Gutenberg-Richter relation gives the number of earthquakes of a magnitude or more as a straight line of slope b on a logarithmic scale ([Gutenberg and Richter (1944)](#ref-GR1944a)), and the modified Omori formula gives the rate of aftershocks after a main shock ([Utsu, Ogata and Matsu'ura (1995)](#ref-UOM1995a)). The tab Earthquakes of Natural Hazards reads the events of a region from INGV, USGS or the EMSC, finds the magnitude above which the catalogue is complete, and estimates the b-value; the wiki Earthquakes describes it.

## Extreme Heat and Frost

The indices of extremes coordinated by the Expert Team on Climate Change Detection and Indices (ETCCDI) count days above or below fixed or relative thresholds, so that studies from different parts of the world fit together ([Zhang et al. (2011)](#ref-ZAHJK...2011a)). The tab Extreme Heat and Frost of Natural Hazards computes them for each year from ERA5's daily highest and lowest temperatures, and compares the first years with the last; the wiki Extreme Temperature describes it.

## Tropical Storms

IBTrACS collects the best tracks of tropical cyclones from the Regional Specialized Meteorological Centers and other agencies into one product, keeping the original intensities of each agency ([Knapp et al. (2010)](#ref-KKLDN2010a)). The tab Tropical Storms of Natural Hazards finds the storms of a basin whose track passed within a distance of a place, with their strongest wind there and its category on the Saffir-Simpson Hurricane Wind Scale ([National Hurricane Center (2026)](#ref-NHC2026a)); the wiki Tropical Storms describes it.

## Landslides

NASA's Global Landslide Catalog lists rainfall-triggered landslides reported in news reports, scholarly articles and other hazard databases ([Kirschbaum et al. (2010)](#ref-KAHLL2010a)). The tab Landslides of Natural Hazards takes the landslides around a place with ERA5's daily rain before each, and its Next Steps fit a rainfall threshold ([Brunetti et al. (2010)](#ref-BPRLV...2010a)) and compare the slopes of the landslides with those of the land ([Lee and Pradhan (2007)](#ref-LP2007a)); the wiki Landslides describes it.

## How the Tabs of Natural Hazards Fit Together

The tabs of Natural Hazards share one pattern: a record of events or of daily values at a place, the extremes taken from it, and how often they come. Wildfire and Landslides count events in an area; River Floods and Extreme Heat and Frost take the extreme of each year from a daily series and give its return levels; Earthquakes and Tropical Storms count the events of each size or category. Two of them read ERA5 through Open-Meteo: Extreme Heat and Frost for its daily temperatures, and Landslides for the rain before each landslide.

## References

<a id="ref-BPRLV...2010a"></a>Brunetti, M. T., Peruccacci, S., Rossi, M., Luciani, S., Valigi, D. and Guzzetti, F. (2010). Rainfall Thresholds for the Possible Occurrence of Landslides in Italy. *Natural Hazards and Earth System Sciences*, 10(3), 447–458. [doi:10.5194/nhess-10-447-2010](https://doi.org/10.5194/nhess-10-447-2010)

<a id="ref-GBRHJ2018a"></a>Giglio, L., Boschetti, L., Roy, D. P., Humber, M. L. and Justice, C. O. (2018). The Collection 6 MODIS Burned Area Mapping Algorithm and Product. *Remote Sensing of Environment*, 217, 72–85. [doi:10.1016/j.rse.2018.08.005](https://doi.org/10.1016/j.rse.2018.08.005)

<a id="ref-GJBR2021a"></a>Giglio, L., Justice, C., Boschetti, L. and Roy, D. (2021). MODIS/Terra+Aqua Burned Area Monthly L3 Global 500m SIN Grid V061. [doi:10.5067/modis/mcd64a1.061](https://doi.org/10.5067/modis/mcd64a1.061)

<a id="ref-GR1944a"></a>Gutenberg, B. and Richter, C. F. (1944). Frequency of Earthquakes in California. *Bulletin of the Seismological Society of America*, 34(4), 185–188. [doi:10.1785/bssa0340040185](https://doi.org/10.1785/bssa0340040185)

<a id="ref-HZAPS...2020a"></a>Harrigan, S., Zsoter, E., Alfieri, L., Prudhomme, C., Salamon, P., Wetterhall, F., Barnard, C., Cloke, H. and Pappenberger, F. (2020). GloFAS-ERA5 Operational Global River Discharge Reanalysis 1979–Present. *Earth System Science Data*, 12(3), 2043–2060. [doi:10.5194/essd-12-2043-2020](https://doi.org/10.5194/essd-12-2043-2020)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-Hos1990a"></a>Hosking, J. R. M. (1990). L-Moments: Analysis and Estimation of Distributions Using Linear Combinations of Order Statistics. *Journal of the Royal Statistical Society: Series B (Methodological)*, 52(1), 105–124. [doi:10.1111/j.2517-6161.1990.tb01775.x](https://doi.org/10.1111/j.2517-6161.1990.tb01775.x)

<a id="ref-HWW1985a"></a>Hosking, J. R. M., Wallis, J. R. and Wood, E. F. (1985). Estimation of the Generalized Extreme-Value Distribution by the Method of Probability-Weighted Moments. *Technometrics*, 27(3), 251–261. [doi:10.1080/00401706.1985.10488049](https://doi.org/10.1080/00401706.1985.10488049)

<a id="ref-IFDSN2026a"></a>International Federation of Digital Seismograph Networks (2026). FDSN Web Services. [www.fdsn.org/webservices](https://www.fdsn.org/webservices/)

<a id="ref-KB2006a"></a>Key, C. H. and Benson, N. C. (2006). *Landscape Assessment (LA): Sampling and Analysis Methods*. RMRS-GTR-164-CD. Fort Collins, CO: USDA Forest Service, Rocky Mountain Research Station. [research.fs.usda.gov/treesearch/24066](https://research.fs.usda.gov/treesearch/24066)

<a id="ref-KAHLL2010a"></a>Kirschbaum, D. B., Adler, R., Hong, Y., Hill, S. and Lerner-Lam, A. (2010). A Global Landslide Catalog for Hazard Applications: Method, Results, and Limitations. *Natural Hazards*, 52(3), 561–575. [doi:10.1007/s11069-009-9401-4](https://doi.org/10.1007/s11069-009-9401-4)

<a id="ref-KKLDN2010a"></a>Knapp, K. R., Kruk, M. C., Levinson, D. H., Diamond, H. J. and Neumann, C. J. (2010). The International Best Track Archive for Climate Stewardship (IBTrACS): Unifying Tropical Cyclone Data. *Bulletin of the American Meteorological Society*, 91(3), 363–376. [doi:10.1175/2009bams2755.1](https://doi.org/10.1175/2009bams2755.1)

<a id="ref-LP2007a"></a>Lee, S. and Pradhan, B. (2007). Landslide Hazard Mapping at Selangor, Malaysia Using Frequency Ratio and Logistic Regression Models. *Landslides*, 4(1), 33–41. [doi:10.1007/s10346-006-0047-y](https://doi.org/10.1007/s10346-006-0047-y)

<a id="ref-NHC2026a"></a>National Hurricane Center (2026). Saffir-Simpson Hurricane Wind Scale. [www.nhc.noaa.gov/aboutsshws.php](https://www.nhc.noaa.gov/aboutsshws.php)

<a id="ref-UOM1995a"></a>Utsu, T., Ogata, Y. and Matsu'ura, R. S. (1995). The Centenary of the Omori Formula for a Decay Law of Aftershock Activity. *Journal of Physics of the Earth*, 43(1), 1–33. [doi:10.4294/jpe1952.43.1](https://doi.org/10.4294/jpe1952.43.1)

<a id="ref-ZAHJK...2011a"></a>Zhang, X., Alexander, L., Hegerl, G. C., Jones, P., Klein Tank, A., Peterson, T. C., Trewin, B. and Zwiers, F. W. (2011). Indices for monitoring changes in extremes based on daily temperature and precipitation data. *WIREs Climate Change*, 2(6), 851–870. [doi:10.1002/wcc.147](https://doi.org/10.1002/wcc.147)

## See Also
- [Factsheet](factsheet.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Wildfire](wildfire.md) · [River Floods](river-floods.md) · [Earthquakes](earthquakes.md) · [Extreme Temperature](extreme-temperature.md) · [Tropical Storms](tropical-storms.md) · [Landslides](landslides.md)
