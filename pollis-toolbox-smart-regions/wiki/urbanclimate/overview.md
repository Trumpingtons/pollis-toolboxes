# Urban Climate and Environmental Resilience — Overview

## Urban Climate and Environmental Resilience in the Software of Smart Cities

Sensors of air quality, the sanitary checks of drinking water, gauges of river level and flow, rain gauges and weather stations are among the sources of data that smart-city software watches. Urban Climate and Environmental Resilience takes one open source for each: the air quality measurements that the countries of the European Union report to the European Environment Agency ([European Environment Agency (2026)](#ref-EEA2026a)), the checks of drinking water in France ([Hub'Eau (2026)](#ref-Hub2026a)), the Environment Agency's river levels, flows, rainfall and flood warnings in England ([Environment Agency (2026a)](#ref-EA2026a); [Environment Agency (2026b)](#ref-EA2026b)), and the hourly observations of Météo-France ([Météo-France (2026)](#ref-MF2026a)), and computes on each a measure from the literature of air quality, hydrology and urban climate.

## Air Quality: Pollutants Against Guideline Levels and Limit Values

The World Health Organization's air quality guidelines of 2021 recommend guideline levels for the long-term and short-term concentrations of particulate matter, ozone, nitrogen dioxide, sulfur dioxide and carbon monoxide, from systematic reviews of their effects on health ([World Health Organization (2021)](#ref-WHO2021a)). The European Union sets limit values and target values for the same pollutants in its directive on ambient air quality ([European Parliament and Council of the European Union (2008)](#ref-EPCEU2008a)), and its recast of 2024 sets values to be attained by 2030, closer to the WHO's ([European Parliament and Council of the European Union (2024)](#ref-EPCEU2024a)). Air Quality reads the hourly concentrations of the sampling points of a city from the EEA and sets their means against both. The method is in [Air Quality](air-quality.md).

## Drinking Water: The Sanitary Checks of Tap Water

The European Union's drinking water directive sets the minimum requirements for the microbiological, chemical and indicator parameters of water intended for human consumption, and their monitoring ([European Parliament and Council of the European Union (2020)](#ref-EPCEU2020a)). In France, the results of the sanitary checks of the water distributed in each commune are published by the ministry in charge of health and distributed by Hub'Eau, sample by sample, with the quality limits and references of each parameter and the conformity of each sample ([Hub'Eau (2026)](#ref-Hub2026a)). Drinking Water reads a commune's year of checks. The method is in [Drinking Water](drinking-water.md).

## River Levels: Rivers and Flood Warnings Now

The Environment Agency publishes the readings of its river level stations in England, with the scales of their levels, and the flood alerts and warnings in force, updated every 15 minutes ([Environment Agency (2026b)](#ref-EA2026b)). River Levels reads the latest level of each station around a place and sets it within the typical range of the station and against its records. The method is in [River Levels](river-levels.md).

## Urban Runoff: How an Urban Stream Answers a Storm

Leopold summarised the effects of urbanisation on hydrology for planners ([Leopold (1968)](#ref-Leo1968a)), and Walsh and colleagues described the consistently observed degradation of urban streams, the urban stream syndrome, whose symptoms include a flashier hydrograph, driven mainly by urban stormwater runoff delivered to streams by hydraulically efficient drainage systems ([Walsh et al. (2005)](#ref-WRFCG...2005a)). Urban Runoff takes the flow of an urban stream and the rain of the gauges near it, separates the quickflow of each storm by Hewlett and Hibbert's line ([Hewlett and Hibbert (1967)](#ref-HH1967a)), and computes the curve number of each storm by Hawkins's method ([Hawkins (1993)](#ref-Haw1993a)) for the runoff equation of the Soil Conservation Service ([Soil Conservation Service (1986)](#ref-SCS1986a)). The method is in [Urban Runoff](urban-runoff.md).

## Urban Heat Island: A City Warmer than the Country

An urban heat island is the difference between the air temperature of a city and of the country around it; Oke set out its energetic basis ([Oke (1982)](#ref-Oke1982a)). Morris, Simmonds and Plummer found the nocturnal heat island of Melbourne largest with low wind speeds and little or no cloud ([Morris, Simmonds and Plummer (2001)](#ref-MSP2001a)), and Stewart found that half of the heat island studies he reviewed did not sufficiently control the confounding effects of weather, relief or time ([Stewart (2011)](#ref-Ste2011a)). Urban Heat Island takes the hourly temperature of a city station and of the rural stations around it from Météo-France, with the wind and cloud cover of a weather station. The method is in [Urban Heat Island](urban-heat-island.md).

## References

<a id="ref-EA2026a"></a>Environment Agency (2026a). Hydrology API. [environment.data.gov.uk/hydrology/doc/reference](https://environment.data.gov.uk/hydrology/doc/reference)

<a id="ref-EA2026b"></a>Environment Agency (2026b). Real Time flood-monitoring API. [environment.data.gov.uk/flood-monitoring/doc/reference](https://environment.data.gov.uk/flood-monitoring/doc/reference)

<a id="ref-EEA2026a"></a>European Environment Agency (2026). Air Quality Download Service. [eeadmz1-downloads-webapp.azurewebsites.net](https://eeadmz1-downloads-webapp.azurewebsites.net/)

<a id="ref-EPCEU2008a"></a>European Parliament and Council of the European Union (2008). Directive 2008/50/EC of the European Parliament and of the Council of 21 May 2008 on ambient air quality and cleaner air for Europe. *Official Journal of the European Union*, L 152, 1–44. [eur-lex.europa.eu/eli/dir/2008/50/oj](https://eur-lex.europa.eu/eli/dir/2008/50/oj)

<a id="ref-EPCEU2020a"></a>European Parliament and Council of the European Union (2020). Directive (EU) 2020/2184 of the European Parliament and of the Council of 16 December 2020 on the quality of water intended for human consumption (recast). *Official Journal of the European Union*, L 435, 1–62. [eur-lex.europa.eu/eli/dir/2020/2184/oj](https://eur-lex.europa.eu/eli/dir/2020/2184/oj)

<a id="ref-EPCEU2024a"></a>European Parliament and Council of the European Union (2024). Directive (EU) 2024/2881 of the European Parliament and of the Council of 23 October 2024 on ambient air quality and cleaner air for Europe (recast). *Official Journal of the European Union*, L 2024/2881. [eur-lex.europa.eu/eli/dir/2024/2881/oj](https://eur-lex.europa.eu/eli/dir/2024/2881/oj)

<a id="ref-Haw1993a"></a>Hawkins, R. H. (1993). Asymptotic Determination of Runoff Curve Numbers from Data. *Journal of Irrigation and Drainage Engineering*, 119(2), 334–345. [doi:10.1061/(ASCE)0733-9437(1993)119:2(334)](https://doi.org/10.1061/(ASCE)0733-9437(1993)119:2(334))

<a id="ref-HH1967a"></a>Hewlett, J. D. and Hibbert, A. R. (1967). Factors affecting the response of small watersheds to precipitation in humid areas. In Sopper, W. E. and Lull, H. W. (eds.), *Forest Hydrology*, 275–290. Oxford: Pergamon Press.

<a id="ref-Hub2026a"></a>Hub'Eau (2026). API Qualité de l'eau potable. [hubeau.eaufrance.fr/page/api-qualite-eau-potable](https://hubeau.eaufrance.fr/page/api-qualite-eau-potable)

<a id="ref-Leo1968a"></a>Leopold, L. B. (1968). *Hydrology for urban land planning: A guidebook on the hydrologic effects of urban land use*. Circular 554. Washington, DC: U.S. Geological Survey. [doi:10.3133/cir554](https://doi.org/10.3133/cir554)

<a id="ref-MSP2001a"></a>Morris, C. J. G., Simmonds, I. and Plummer, N. (2001). Quantification of the Influences of Wind and Cloud on the Nocturnal Urban Heat Island of a Large City. *Journal of Applied Meteorology*, 40(2), 169–182. [doi:10.1175/1520-0450(2001)040<0169:QOTIOW>2.0.CO;2](https://doi.org/10.1175/1520-0450(2001)040<0169:QOTIOW>2.0.CO;2)

<a id="ref-MF2026a"></a>Météo-France (2026). Données climatologiques de base - horaires. [www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires](https://www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires/)

<a id="ref-Oke1982a"></a>Oke, T. R. (1982). The energetic basis of the urban heat island. *Quarterly Journal of the Royal Meteorological Society*, 108(455), 1–24. [doi:10.1002/qj.49710845502](https://doi.org/10.1002/qj.49710845502)

<a id="ref-SCS1986a"></a>Soil Conservation Service (1986). *Urban Hydrology for Small Watersheds*. Technical Release 55. Washington, DC: United States Department of Agriculture. [www.nrcs.usda.gov/sites/default/files/2022-10/tr55.pdf](https://www.nrcs.usda.gov/sites/default/files/2022-10/tr55.pdf)

<a id="ref-Ste2011a"></a>Stewart, I. D. (2011). A systematic review and scientific critique of methodology in modern urban heat island literature. *International Journal of Climatology*, 31(2), 200–217. [doi:10.1002/joc.2141](https://doi.org/10.1002/joc.2141)

<a id="ref-WRFCG...2005a"></a>Walsh, C. J., Roy, A. H., Feminella, J. W., Cottingham, P. D., Groffman, P. M. and Morgan, R. P. (2005). The urban stream syndrome: current knowledge and the search for a cure. *Journal of the North American Benthological Society*, 24(3), 706–723. [doi:10.1899/04-028.1](https://doi.org/10.1899/04-028.1)

<a id="ref-WHO2021a"></a>World Health Organization (2021). *WHO global air quality guidelines: particulate matter (PM2.5 and PM10), ozone, nitrogen dioxide, sulfur dioxide and carbon monoxide*. Geneva: World Health Organization. [iris.who.int/handle/10665/345334](https://iris.who.int/handle/10665/345334)

## See Also
- [Factsheet](factsheet.md) · [Air Quality](air-quality.md) · [Drinking Water](drinking-water.md) · [River Levels](river-levels.md) · [Urban Runoff](urban-runoff.md) · [Urban Heat Island](urban-heat-island.md) · [Decision Guide](decision-guide.md)
