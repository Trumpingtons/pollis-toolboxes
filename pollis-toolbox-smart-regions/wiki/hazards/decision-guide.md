# Natural Hazards — Decision Guide

## Which Tab of Natural Hazards to Use

| Question | Tab |
|---|---|
| How much land burns each year and in which months, how often the same land burns, and how severely | Wildfire |
| How large the annual peak of a river is likely to be once in 10, 50 or 100 years, and how rare a past flood was | River Floods |
| How many earthquakes of each magnitude a region has, down to which magnitude the catalogue is complete, and how aftershocks decay | Earthquakes |
| How hot days, warm nights, frost and spells of heat and cold have changed, and how hot or cold the extreme day of a year can be | Extreme Heat and Frost |
| Which tropical storms passed near a place, how strong they were, and how often a storm of each category comes | Tropical Storms |
| When and why landslides happened, how much rain fell before them, and on which slopes | Landslides |

## Choosing the Place and Radius of Natural Hazards

The tabs Wildfire, Earthquakes, Tropical Storms and Landslides of the panel Natural Hazards count the events within the Radius of the place: a square for Wildfire, a circle for the others. A larger Radius gives more events, and so steadier counts, a b-value from more events ([Shi and Bolt (1982)](#ref-SB1982a)) or a threshold from more rainfall events, but mixes places that differ, as the magnitude of completeness can vary by one unit over less than 50 km ([Wiemer and Wyss (2000)](#ref-WW2000a)). River Floods and Extreme Heat and Frost read one cell of GloFAS and of ERA5 at the place; for River Floods, Open-Meteo suggests varying the coordinates by 0.1° when the cell does not follow the river ([Open-Meteo (2026)](#ref-Ope2026c)).

## Choosing the Years of Natural Hazards

Each tab of the panel Natural Hazards reads the years its data hold: MODIS's burned area from November 2000 on the Planetary Computer ([Microsoft (2026)](#ref-Mic2026a)), GloFAS from 1984 ([Open-Meteo (2026)](#ref-Ope2026c)), ERA5 from 1940 ([Open-Meteo (2026)](#ref-Ope2026b)), ISIDe from 1985 ([ISIDe Working Group (2007)](#ref-IWG2007a)), and IBTrACS from the 1840s ([Knapp et al. (2019)](#ref-KDKKS2019a)). Extreme Heat and Frost needs years that include its base period, 1961 to 1990 ([Zhang et al. (2011)](#ref-ZAHJK...2011a)), and Landslides reads all the years of the catalogue's export.

## Choosing the Catalogue of Earthquakes

The tab Earthquakes of Natural Hazards offers INGV, whose ISIDe covers the Italian region ([ISIDe Working Group (2007)](#ref-IWG2007a)), the U.S. Geological Survey's ComCat ([U.S. Geological Survey (2017)](#ref-USGS2017a)) and the EMSC's Seismic Portal ([European-Mediterranean Seismological Centre (2026)](#ref-EMSC2026a)), the last two for the world. Wiemer and Wyss recommend that studies depending on complete sets of small earthquakes keep to areas with similar completeness, or raise the minimum magnitude to its highest common value ([Wiemer and Wyss (2000)](#ref-WW2000a)); the Smallest Magnitude sets what the tab asks for, and the b-value uses only the events of the magnitude of completeness or more.

## Choosing Between the Gumbel and GEV Distributions

The tab River Floods of Natural Hazards fits both: the Gumbel distribution has a fixed L-skewness, and the generalized extreme-value distribution a shape parameter that the L-skewness of the peaks sets ([Hosking (1990)](#ref-Hos1990a); [Hosking, Wallis and Wood (1985)](#ref-HWW1985a)). The Next Step Month of the Annual Peaks gives the L-skewness of the peaks beside that of the Gumbel distribution, and The Fits Against the Peaks puts both fits beside the peaks at Gringorten's plotting positions ([Gringorten (1963)](#ref-Gri1963a)).

## Choosing When the Year Starts in River Floods

The tab River Floods of Natural Hazards takes the largest daily discharge of each year from January, or from October with Year Starts In set to October. Where floods come in winter, a year from January can split one season's floods between two years, and the Next Step Month of the Annual Peaks shows in which months the peaks fall.

## Choosing the Basin of Tropical Storms

IBTrACS's files are subset by basin ([Knapp et al. (2019)](#ref-KDKKS2019a)), and the tab Tropical Storms of Natural Hazards reads one: the South Indian, North Atlantic, eastern North Pacific, western North Pacific, North Indian, South Pacific or South Atlantic. A place near the boundary between two basins can be read with each.

## References

<a id="ref-EMSC2026a"></a>European-Mediterranean Seismological Centre (2026). Seismic Portal: FDSN Event Web Service. [www.seismicportal.eu/fdsn-wsevent.html](https://www.seismicportal.eu/fdsn-wsevent.html)

<a id="ref-Gri1963a"></a>Gringorten, I. I. (1963). A Plotting Rule for Extreme Probability Paper. *Journal of Geophysical Research*, 68(3), 813–814. [doi:10.1029/jz068i003p00813](https://doi.org/10.1029/jz068i003p00813)

<a id="ref-Hos1990a"></a>Hosking, J. R. M. (1990). L-Moments: Analysis and Estimation of Distributions Using Linear Combinations of Order Statistics. *Journal of the Royal Statistical Society: Series B (Methodological)*, 52(1), 105–124. [doi:10.1111/j.2517-6161.1990.tb01775.x](https://doi.org/10.1111/j.2517-6161.1990.tb01775.x)

<a id="ref-HWW1985a"></a>Hosking, J. R. M., Wallis, J. R. and Wood, E. F. (1985). Estimation of the Generalized Extreme-Value Distribution by the Method of Probability-Weighted Moments. *Technometrics*, 27(3), 251–261. [doi:10.1080/00401706.1985.10488049](https://doi.org/10.1080/00401706.1985.10488049)

<a id="ref-IWG2007a"></a>ISIDe Working Group (2007). Italian Seismological Instrumental and Parametric Database (ISIDe). [doi:10.13127/iside](https://doi.org/10.13127/iside)

<a id="ref-KDKKS2019a"></a>Knapp, K. R., Diamond, H. J., Kossin, J. P., Kruk, M. C. and Schreck, C. J. (2019). International Best Track Archive for Climate Stewardship (IBTrACS) Project, Version 4. [doi:10.25921/82ty-9e16](https://doi.org/10.25921/82ty-9e16)

<a id="ref-Mic2026a"></a>Microsoft (2026). Planetary Computer: MODIS Burned Area Monthly. [planetarycomputer.microsoft.com/dataset/modis-64A1-061](https://planetarycomputer.microsoft.com/dataset/modis-64A1-061)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-Ope2026c"></a>Open-Meteo (2026). Flood API. [open-meteo.com/en/docs/flood-api](https://open-meteo.com/en/docs/flood-api)

<a id="ref-SB1982a"></a>Shi, Y. and Bolt, B. A. (1982). The Standard Error of the Magnitude-Frequency b Value. *Bulletin of the Seismological Society of America*, 72(5), 1677–1687. [doi:10.1785/bssa0720051677](https://doi.org/10.1785/bssa0720051677)

<a id="ref-USGS2017a"></a>U.S. Geological Survey (2017). Advanced National Seismic System (ANSS) Comprehensive Catalog. [doi:10.5066/f7ms3qzh](https://doi.org/10.5066/f7ms3qzh)

<a id="ref-WW2000a"></a>Wiemer, S. and Wyss, M. (2000). Minimum Magnitude of Completeness in Earthquake Catalogs: Examples from Alaska, the Western United States, and Japan. *Bulletin of the Seismological Society of America*, 90(4), 859–869. [doi:10.1785/0119990114](https://doi.org/10.1785/0119990114)

<a id="ref-ZAHJK...2011a"></a>Zhang, X., Alexander, L., Hegerl, G. C., Jones, P., Klein Tank, A., Peterson, T. C., Trewin, B. and Zwiers, F. W. (2011). Indices for monitoring changes in extremes based on daily temperature and precipitation data. *WIREs Climate Change*, 2(6), 851–870. [doi:10.1002/wcc.147](https://doi.org/10.1002/wcc.147)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Wildfire](wildfire.md) · [River Floods](river-floods.md) · [Earthquakes](earthquakes.md) · [Extreme Temperature](extreme-temperature.md) · [Tropical Storms](tropical-storms.md) · [Landslides](landslides.md)
