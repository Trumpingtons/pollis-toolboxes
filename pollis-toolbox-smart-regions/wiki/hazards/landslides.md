# Landslides

## NASA's Global Landslide Catalog

The Global Landslide Catalog compiles rainfall-triggered landslide events from news reports, scholarly articles and other hazard databases; it may represent only a subset of the rainfall-triggered landslides of the globe, for lack of reports, and so gives a lower bound on their number ([Kirschbaum et al. (2010)](#ref-KAHLL2010a)). It has been compiled since 2007 at NASA's Goddard Space Flight Center, and the dataset on data.nasa.gov was a one-time export from it ([NASA Goddard Space Flight Center (2026)](#ref-NASA2026c)). The tab Landslides of the panel Natural Hazards reads that export with the function `landslide_catalog` of SmartRegions.jl and keeps the landslides within the Radius of the place.

## Patterns and Biases of the Catalogue

Kirschbaum, Stanley and Zhou find that landslides were reported most frequently from July to September, that fewer than 5% of the fatalities were reported in North America, which suggests under-reporting in other regions, and that, in spite of several reporting and cataloguing biases, the catalogue is valuable for characterising global patterns of landslide occurrence ([Kirschbaum, Stanley and Zhou (2015)](#ref-KSZ2015a)). The tab Landslides of Natural Hazards gives the landslides around the place by trigger, kind, month and the accuracy of their location, and the deaths reported.

## The Rain Before Each Landslide

Kirschbaum, Stanley and Zhou compare the landslides of the catalogue with satellite estimates of precipitation, and find that about 60% of those considered had daily precipitation above the 95th percentile of their location ([Kirschbaum, Stanley and Zhou (2015)](#ref-KSZ2015a)). The tab Landslides of Natural Hazards reads, with the function `era5_before` of SmartRegions.jl, ERA5's daily rain ([Hersbach et al. (2020)](#ref-HBBHH...2020a)) at the point of each landslide on the 60 days that end on its date, and gives the rain of the day and of the 3, 10 and 30 days before.

## Rainfall Events

Brunetti et al. measure, for each rainfall event that resulted in a landslide, its duration D and its cumulated rainfall E, and establish rainfall thresholds from them ([Brunetti et al. (2010)](#ref-BPRLV...2010a)). The function `rain_event` of SmartRegions.jl takes the event that ends on the day of a landslide back to the first wet day after two dry days in a row, with daily rain in place of hourly; the Next Step Rain Events Cut by the Window of the tab Landslides of Natural Hazards lists the events, and those that began before the 60 days read.

## Rainfall Thresholds

Caine found from published records a limiting threshold of rainfall intensity and duration for shallow landsliding and debris flows ([Caine (1980)](#ref-Cai1980a)), and Guzzetti et al. updated it from a worldwide set of rainfall events ([Guzzetti et al. (2008)](#ref-GPRS2008a)). Brunetti et al. determine thresholds by a Bayesian method and by a frequentist method, the Bayesian method more suited to small sets of data and the frequentist method better with large ones ([Brunetti et al. (2010)](#ref-BPRLV...2010a)). The function `power_threshold` of SmartRegions.jl follows the frequentist method, and the Next Step A Rainfall Threshold of the tab Landslides of Natural Hazards fits it to the events not cut by the window, with the threshold below which 5% of them lie.

## The Slopes the Landslides Fell On

Lee and Pradhan measure the relation between landslides and each of their factors by the frequency ratio, and compare it with logistic regression for mapping landslide hazard ([Lee and Pradhan (2007)](#ref-LP2007a)). The Next Step Slopes of the Landslides of the tab Landslides of Natural Hazards gives, with the function `frequency_ratio` of SmartRegions.jl, the frequency ratio of classes of slope, from the slope of the Copernicus DEM ([European Space Agency and Airbus (2022)](#ref-ESAA2022a)) on cells of 90 m by the method of Zevenbergen and Thorne ([Zevenbergen and Thorne (1987)](#ref-ZT1987a)), at the landslides placed within 1 km.

## References

<a id="ref-BPRLV...2010a"></a>Brunetti, M. T., Peruccacci, S., Rossi, M., Luciani, S., Valigi, D. and Guzzetti, F. (2010). Rainfall Thresholds for the Possible Occurrence of Landslides in Italy. *Natural Hazards and Earth System Sciences*, 10(3), 447–458. [doi:10.5194/nhess-10-447-2010](https://doi.org/10.5194/nhess-10-447-2010)

<a id="ref-Cai1980a"></a>Caine, N. (1980). The Rainfall Intensity - Duration Control of Shallow Landslides and Debris Flows. *Geografiska Annaler: Series A, Physical Geography*, 62(1-2), 23–27. [doi:10.1080/04353676.1980.11879996](https://doi.org/10.1080/04353676.1980.11879996)

<a id="ref-ESAA2022a"></a>European Space Agency and Airbus (2022). Copernicus DEM. [doi:10.5270/ESA-c5d3d65](https://doi.org/10.5270/ESA-c5d3d65)

<a id="ref-GPRS2008a"></a>Guzzetti, F., Peruccacci, S., Rossi, M. and Stark, C. P. (2008). The Rainfall Intensity–Duration Control of Shallow Landslides and Debris Flows: An Update. *Landslides*, 5(1), 3–17. [doi:10.1007/s10346-007-0112-1](https://doi.org/10.1007/s10346-007-0112-1)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-KAHLL2010a"></a>Kirschbaum, D. B., Adler, R., Hong, Y., Hill, S. and Lerner-Lam, A. (2010). A Global Landslide Catalog for Hazard Applications: Method, Results, and Limitations. *Natural Hazards*, 52(3), 561–575. [doi:10.1007/s11069-009-9401-4](https://doi.org/10.1007/s11069-009-9401-4)

<a id="ref-KSZ2015a"></a>Kirschbaum, D., Stanley, T. and Zhou, Y. (2015). Spatial and Temporal Analysis of a Global Landslide Catalog. *Geomorphology*, 249, 4–15. [doi:10.1016/j.geomorph.2015.03.016](https://doi.org/10.1016/j.geomorph.2015.03.016)

<a id="ref-LP2007a"></a>Lee, S. and Pradhan, B. (2007). Landslide Hazard Mapping at Selangor, Malaysia Using Frequency Ratio and Logistic Regression Models. *Landslides*, 4(1), 33–41. [doi:10.1007/s10346-006-0047-y](https://doi.org/10.1007/s10346-006-0047-y)

<a id="ref-NASA2026c"></a>NASA Goddard Space Flight Center (2026). Global Landslide Catalog Export. [catalog.data.gov/dataset/global-landslide-catalog-export](https://catalog.data.gov/dataset/global-landslide-catalog-export)

<a id="ref-ZT1987a"></a>Zevenbergen, L. W. and Thorne, C. R. (1987). Quantitative analysis of land surface topography. *Earth Surface Processes and Landforms*, 12, 47–56. [doi:10.1002/esp.3290120107](https://doi.org/10.1002/esp.3290120107)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Extreme Temperature](extreme-temperature.md) · [Tropical Storms](tropical-storms.md)
