# Urban Climate and Environmental Resilience — Diagnostics

## Missing Hours of Air Quality

A sampling point of air quality can miss hours, weeks or most of a year, when an analyser fails, is serviced or is moved. Valid Hours by Month gives, for each sampling point and pollutant, the share of the hours of each month with a valid measurement, and the months below 75%. The directive on ambient air quality counts a daily mean as valid with 18 of its 24 hourly values ([European Parliament and Council of the European Union (2008)](#ref-EPCEU2008a)); an annual mean from a sampling point with few valid hours, such as one that stopped in January, describes only the hours it measured. The up-to-date data of the year in progress are not verified, and can change when the country verifies them ([European Environment Agency (2026)](#ref-EEA2026a)).

## Sampling Points Without Names

The Air Quality Download Service gives each series under the code of its sampling point; the names, types and positions of the stations are in the EEA's metadata of stations, apart from the measurements ([European Environment Agency (2026)](#ref-EEA2026a)). Air Quality names the sampling points by their codes, whose part after SPO- is the code of the station, and after the underscore the code of the pollutant: 8 for NO2, 5 for PM10, 6001 for PM2.5 and 7 for O3.

## Checks of Drinking Water

A sample of drinking water checks only some parameters, and some parameters are checked in few samples a year: Parameters Measured gives the number of results of each. A result written as below a threshold of quantification, such as <0,5, is not set against the limits. A limit or reference can differ between the points of sampling of a parameter; Key Parameters gives every limit and reference written for it. The network of a sample can name several networks when the water of a place comes from more than one; Networks puts each mix under one name ([Hub'Eau (2026)](#ref-Hub2026a)).

## Stale River Levels and the Scales of a Station

A river level station can stop reporting or report late: Readings Now gives the time of each station's latest reading and marks those older than two hours. The scales of a station are those the Environment Agency publishes ([Environment Agency (2026b)](#ref-EA2026b)): at some stations the highest recent reading is old, or lies within the typical range, and River Levels says that a level exceeds the highest recent only when it is also above the typical range. The two sides of a lock or sluice, the Stage and the Downstream Stage, have their own scales.

## Readings of Doubtful Quality in Urban Runoff

Each reading of the Hydrology API has a quality grade ([Environment Agency (2026a)](#ref-EA2026a)): Readings Check gives the readings of the flow and of each rain gauge by grade, with the rain of each gauge. A rain gauge whose readings are all Suspect, or whose rain differs much from that of the other gauge, weighs on every storm; Rain Gauges sets how many of the nearest are averaged. A storm with several bursts of rain can have its peak flow after an earlier burst than its most intense, and so a negative lag; Largest Storm draws the rain and the flow of the storm with most rain. A storm whose quickflow is missing had no flow reading within an hour of its start.

## Choosing the Rural Stations of the Heat Island

The heat island measured depends on the stations chosen as rural, their distance and their altitude; Stewart found that half of the heat island studies he reviewed did not sufficiently control the confounding effects of weather, relief or time ([Stewart (2011)](#ref-Ste2011a)). Rural Stations lists the stations of the Departments with their distance from the City Station, altitude and hours with a temperature, and marks the rural ones. A rural station in a valley or on a hill, or near a town of its own, measures more than the effect of the city; Stewart and Oke's local climate zones describe each site by its surface structure and cover rather than as urban or rural ([Stewart and Oke (2012)](#ref-SO2012a)). The hours of Météo-France are in UTC, labelled at the end of the hour ([Météo-France (2026)](#ref-MF2026a)).

## References

<a id="ref-EA2026a"></a>Environment Agency (2026a). Hydrology API. [environment.data.gov.uk/hydrology/doc/reference](https://environment.data.gov.uk/hydrology/doc/reference)

<a id="ref-EA2026b"></a>Environment Agency (2026b). Real Time flood-monitoring API. [environment.data.gov.uk/flood-monitoring/doc/reference](https://environment.data.gov.uk/flood-monitoring/doc/reference)

<a id="ref-EEA2026a"></a>European Environment Agency (2026). Air Quality Download Service. [eeadmz1-downloads-webapp.azurewebsites.net](https://eeadmz1-downloads-webapp.azurewebsites.net/)

<a id="ref-EPCEU2008a"></a>European Parliament and Council of the European Union (2008). Directive 2008/50/EC of the European Parliament and of the Council of 21 May 2008 on ambient air quality and cleaner air for Europe. *Official Journal of the European Union*, L 152, 1–44. [eur-lex.europa.eu/eli/dir/2008/50/oj](https://eur-lex.europa.eu/eli/dir/2008/50/oj)

<a id="ref-Hub2026a"></a>Hub'Eau (2026). API Qualité de l'eau potable. [hubeau.eaufrance.fr/page/api-qualite-eau-potable](https://hubeau.eaufrance.fr/page/api-qualite-eau-potable)

<a id="ref-MF2026a"></a>Météo-France (2026). Données climatologiques de base - horaires. [www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires](https://www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires/)

<a id="ref-Ste2011a"></a>Stewart, I. D. (2011). A systematic review and scientific critique of methodology in modern urban heat island literature. *International Journal of Climatology*, 31(2), 200–217. [doi:10.1002/joc.2141](https://doi.org/10.1002/joc.2141)

<a id="ref-SO2012a"></a>Stewart, I. D. and Oke, T. R. (2012). Local Climate Zones for Urban Temperature Studies. *Bulletin of the American Meteorological Society*, 93(12), 1879–1900. [doi:10.1175/BAMS-D-11-00019.1](https://doi.org/10.1175/BAMS-D-11-00019.1)

## See Also
- [Air Quality](air-quality.md) · [Drinking Water](drinking-water.md) · [River Levels](river-levels.md) · [Urban Runoff](urban-runoff.md) · [Urban Heat Island](urban-heat-island.md) · [Decision Guide](decision-guide.md)
