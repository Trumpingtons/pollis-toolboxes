# Urban Heat Island

## The Urban Heat Island

An urban heat island is the difference between the air temperature of a city and that of the country around it. Oke set out its energetic basis ([Oke (1982)](#ref-Oke1982a)). Morris, Simmonds and Plummer, over twenty years of daily data at 06:00 from stations in and around Melbourne, found a mean heat island of 1.13 °C, largest in summer and smallest in winter, and found it inversely proportional to approximately the fourth root of both the wind speed and the cloud amount ([Morris, Simmonds and Plummer (2001)](#ref-MSP2001a)).

## Météo-France's Hourly Observations

Météo-France publishes, under the Licence Ouverte, the basic hourly climatological data of its weather stations: for each department and decade, a file with the hourly observations of each station, among them the temperature under shelter, the wind, the cloud cover, rainfall, humidity and sunshine, with the position and altitude of the station; the file of the current years is updated each day ([Météo-France (2026)](#ref-MF2026a)). The function `meteofrance_hourly` of SmartRegions.jl reads the files of the Departments for the Year, keeps them in the folder urbanclimate, and writes the table `weather`: the station, its name, position and altitude, the time at the end of the hour in UTC, the temperature in °C, the mean wind over 10 minutes at 10 m in m/s, the cloud cover in oktas, the rain in mm, the sunshine in minutes and the humidity in %.

## The City Station and the Rural Stations

Urban Heat Island compares the City Station with the rural stations, those between Rural From and Rural To km from it that have a temperature in at least 90% of the hours of the station with most; each hour's rural temperature is the mean of the rural stations, when three quarters of them have a temperature. The table `island` gives, for each hour, the temperature of the city, of the country and their difference, with the wind and cloud cover of the Weather Station. Stewart found that half of the 190 heat island studies he reviewed did not sufficiently control the confounding effects of weather, relief or time, and that three quarters did not report basic metadata on the instruments and the field sites ([Stewart (2011)](#ref-Ste2011a)); Rural Stations gives the distance and altitude of each station, and Urban Heat Island the range of altitudes of the rural ones.

## Hours, Seasons and Weather of the Heat Island

Urban Heat Island gives the mean difference over all hours, at night, the hours ending from 0:00 to 4:00 UTC, and in the day, the hours ending from 11:00 to 15:00 UTC, by season. Heat Island by Hour of the Day draws the mean difference at each hour for each season. Heat Island by Wind and Cloud gives the mean difference at night for classes of wind speed, below 2, 2 to 5, and 5 m/s or more, and of cloud cover, 0 to 2, 3 to 5 and 6 to 8 oktas; Morris, Simmonds and Plummer found low wind speeds and little or no cloud typically associated with the largest heat island, and eight oktas of cloud and winds above 5 m/s with a modest one ([Morris, Simmonds and Plummer (2001)](#ref-MSP2001a)).

## Local Climate Zones

Stewart and Oke proposed local climate zones to replace the description of field sites as only urban or rural: 17 zone types at the local scale, each unique in its combination of surface structure, cover and human activity, as a standard framework for reporting and comparing field sites and their temperature observations ([Stewart and Oke (2012)](#ref-SO2012a)). The stations of a city differ among themselves: Stations within the City gives the mean temperature of each station within 10 km of the City Station less that of the City Station, at night and in the day, with its altitude. Bowler and colleagues reviewed systematically the empirical evidence on urban greening to cool towns and cities ([Bowler et al. (2010)](#ref-BBKP2010a)).

## Tropical Nights

Among the indices of climate extremes coordinated internationally, tropical nights are the days whose lowest temperature exceeds 20 °C ([Zhang et al. (2011)](#ref-ZAHJK...2011a)). Tropical Nights counts them at the City Station and at each rural station, with the days whose highest temperature exceeds 30 °C, a threshold of the panel; a day runs from the hour ending at 1:00 to the hour ending at 24:00 UTC, and counts when it has 20 hours with a temperature.

## References

<a id="ref-BBKP2010a"></a>Bowler, D. E., Buyung-Ali, L., Knight, T. M. and Pullin, A. S. (2010). Urban greening to cool towns and cities: A systematic review of the empirical evidence. *Landscape and Urban Planning*, 97(3), 147–155. [doi:10.1016/j.landurbplan.2010.05.006](https://doi.org/10.1016/j.landurbplan.2010.05.006)

<a id="ref-MSP2001a"></a>Morris, C. J. G., Simmonds, I. and Plummer, N. (2001). Quantification of the Influences of Wind and Cloud on the Nocturnal Urban Heat Island of a Large City. *Journal of Applied Meteorology*, 40(2), 169–182. [doi:10.1175/1520-0450(2001)040<0169:QOTIOW>2.0.CO;2](https://doi.org/10.1175/1520-0450(2001)040<0169:QOTIOW>2.0.CO;2)

<a id="ref-MF2026a"></a>Météo-France (2026). Données climatologiques de base - horaires. [www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires](https://www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires/)

<a id="ref-Oke1982a"></a>Oke, T. R. (1982). The energetic basis of the urban heat island. *Quarterly Journal of the Royal Meteorological Society*, 108(455), 1–24. [doi:10.1002/qj.49710845502](https://doi.org/10.1002/qj.49710845502)

<a id="ref-Ste2011a"></a>Stewart, I. D. (2011). A systematic review and scientific critique of methodology in modern urban heat island literature. *International Journal of Climatology*, 31(2), 200–217. [doi:10.1002/joc.2141](https://doi.org/10.1002/joc.2141)

<a id="ref-SO2012a"></a>Stewart, I. D. and Oke, T. R. (2012). Local Climate Zones for Urban Temperature Studies. *Bulletin of the American Meteorological Society*, 93(12), 1879–1900. [doi:10.1175/BAMS-D-11-00019.1](https://doi.org/10.1175/BAMS-D-11-00019.1)

<a id="ref-ZAHJK...2011a"></a>Zhang, X., Alexander, L., Hegerl, G. C., Jones, P., Klein Tank, A., Peterson, T. C., Trewin, B. and Zwiers, F. W. (2011). Indices for monitoring changes in extremes based on daily temperature and precipitation data. *WIREs Climate Change*, 2(6), 851–870. [doi:10.1002/wcc.147](https://doi.org/10.1002/wcc.147)

## See Also
- [Overview](overview.md) · [Air Quality](air-quality.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
