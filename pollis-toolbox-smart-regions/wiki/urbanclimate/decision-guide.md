# Urban Climate and Environmental Resilience — Decision Guide

## Which Tab of Urban Climate and Environmental Resilience to Use

| Question | Tab | Data |
|---|---|---|
| How clean is the air of a city, at which hours, and how often does it exceed the WHO guideline levels and the EU limit values? | Air Quality | The EEA's Air Quality Download Service ([European Environment Agency (2026)](#ref-EEA2026a)) |
| Does the tap water of a French commune comply with its quality limits and references? | Drinking Water | Hub'Eau's API of the quality of drinking water ([Hub'Eau (2026)](#ref-Hub2026a)) |
| Which rivers around a place in England stand high now, and which flood warnings are in force? | River Levels | The Environment Agency's real-time flood monitoring ([Environment Agency (2026b)](#ref-EA2026b)) |
| How much of the rain of a storm runs off an urban catchment, how quickly, and with which curve number? | Urban Runoff | The Environment Agency's Hydrology API ([Environment Agency (2026a)](#ref-EA2026a)) |
| How much warmer is a city than the country around it, at which hours and in which weather? | Urban Heat Island | Météo-France's hourly observations ([Météo-France (2026)](#ref-MF2026a)) |

## Choosing the City and Year of Air Quality

The City is named as the European Environment Agency names it, and Cities of the Country lists the cities of a country. A past Year gives verified data; the year in progress gives up-to-date data, not yet verified ([European Environment Agency (2026)](#ref-EEA2026a)). The annual guideline levels and limit values bear on a whole year: a year in progress, or a sampling point with few valid hours, gives a mean of part of a year, which Valid Hours by Month shows.

## Choosing the Commune of Drinking Water

The Commune is its INSEE code, such as 33063 for Bordeaux or 69123 for Lyon. A large commune has more samples and more networks; a small one can have a few samples a year, and some parameters checked once ([Hub'Eau (2026)](#ref-Hub2026a)).

## Choosing the Place of River Levels

The Longitude and Latitude set the place in England and the Distance the stations and the flood warnings around it. A larger Distance takes in more stations and rivers, some far from the place; Flood Warnings Around looks three times as far for warnings ([Environment Agency (2026b)](#ref-EA2026b)).

## Choosing the Gauge and the Storms of Urban Runoff

The Longitude and Latitude set a flow gauge in England within 3 km; Gauges Nearby lists the gauges within 20 km with their rivers and catchment areas. A small catchment with much urban land shows the effects of urban runoff most; a large one mixes them with those of rural land. Rain Gauges sets how many of the nearest rain gauges are averaged. Dry Hours sets how long a break in the rain separates two storms: fewer hours give more and shorter storms, more hours give fewer storms of several bursts. Least Rain leaves out the smallest storms; Hawkins found that the curve numbers of a catchment's storms usually show a trend with their rain ([Hawkins (1993)](#ref-Haw1993a)), which Curve Numbers by Rank shows.

## Choosing the Stations of the Urban Heat Island

The Departments set the stations read: those of the city and of the country around it. The City Station is a station within the city; the Weather Station, whose wind and cloud cover describe the weather, needs both. Rural From and Rural To set the ring of the rural stations: far enough from the city to be outside it, near enough to share its weather, and at altitudes near that of the City Station, which Rural Stations shows ([Stewart (2011)](#ref-Ste2011a)).

## References

<a id="ref-EA2026a"></a>Environment Agency (2026a). Hydrology API. [environment.data.gov.uk/hydrology/doc/reference](https://environment.data.gov.uk/hydrology/doc/reference)

<a id="ref-EA2026b"></a>Environment Agency (2026b). Real Time flood-monitoring API. [environment.data.gov.uk/flood-monitoring/doc/reference](https://environment.data.gov.uk/flood-monitoring/doc/reference)

<a id="ref-EEA2026a"></a>European Environment Agency (2026). Air Quality Download Service. [eeadmz1-downloads-webapp.azurewebsites.net](https://eeadmz1-downloads-webapp.azurewebsites.net/)

<a id="ref-Haw1993a"></a>Hawkins, R. H. (1993). Asymptotic Determination of Runoff Curve Numbers from Data. *Journal of Irrigation and Drainage Engineering*, 119(2), 334–345. [doi:10.1061/(ASCE)0733-9437(1993)119:2(334)](https://doi.org/10.1061/(ASCE)0733-9437(1993)119:2(334))

<a id="ref-Hub2026a"></a>Hub'Eau (2026). API Qualité de l'eau potable. [hubeau.eaufrance.fr/page/api-qualite-eau-potable](https://hubeau.eaufrance.fr/page/api-qualite-eau-potable)

<a id="ref-MF2026a"></a>Météo-France (2026). Données climatologiques de base - horaires. [www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires](https://www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires/)

<a id="ref-Ste2011a"></a>Stewart, I. D. (2011). A systematic review and scientific critique of methodology in modern urban heat island literature. *International Journal of Climatology*, 31(2), 200–217. [doi:10.1002/joc.2141](https://doi.org/10.1002/joc.2141)

## See Also
- [Diagnostics](diagnostics.md) · [Overview](overview.md) · [Factsheet](factsheet.md) · [Air Quality](air-quality.md) · [Urban Runoff](urban-runoff.md) · [Urban Heat Island](urban-heat-island.md)
