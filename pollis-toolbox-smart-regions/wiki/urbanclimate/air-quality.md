# Air Quality

## The European Environment Agency's Air Quality Download Service

The countries of the European Union report to the European Environment Agency the concentrations measured at the sampling points of their monitoring stations under the Union's air quality directives. The EEA's Air Quality Download Service gives them, hour by hour, as verified data (E1a) for past years and up-to-date, unverified data (E2a) for the year in progress, in Parquet files that can be filtered by country, city, pollutant and period, without an account ([European Environment Agency (2026)](#ref-EEA2026a)). Each value carries its unit, a validity flag, negative when the value is not valid, and a verification flag.

## How Air Quality Reads the Measurements

The function `eea_airquality` of SmartRegions.jl asks the service for the hourly NO2, PM10, PM2.5 and O3 of the City in the Country and Year, first among the verified data and then among the up-to-date ones, keeps the files in the folder urbanclimate, and writes the table `air`: the sampling point, the pollutant, the start and end of the hour, as the files give them, the value in µg/m³, and its validity and verification. A sampling point is named by a code that holds the code of its station and of the pollutant, such as SPO-FR31045_8 for the NO2 of the station FR31045. Cities of the Country lists the cities of the service for a country.

## Daily Means and the Largest 8-Hour Mean of Ozone

The directive on ambient air quality counts a daily mean as valid when 75% of its hourly values, 18 of 24, are available, and defines the maximum daily 8-hour mean of ozone from the running 8-hour means of the day, each assigned to the day on which it ends ([European Parliament and Council of the European Union (2008)](#ref-EPCEU2008a)). Air Quality computes, from the valid hours, the table `daily`, the mean of each day of each sampling point and pollutant with 18 valid hours or more, and the table `ozone`, the largest 8-hour mean of O3 of each day, from the 8-hour means with 6 valid hours or more, on the days with 18 such means.

## The WHO Air Quality Guideline Levels of 2021

The World Health Organization's guidelines of 2021 recommend, for the annual mean, guideline levels of 5 µg/m³ of PM2.5, 15 µg/m³ of PM10 and 10 µg/m³ of NO2, and, for the 24-hour mean, 15 µg/m³ of PM2.5, 45 µg/m³ of PM10 and 25 µg/m³ of NO2; for ozone, 100 µg/m³ for the maximum daily 8-hour mean ([World Health Organization (2021)](#ref-WHO2021a)). The short-term guideline levels are expressed as the 99th percentile of the year's daily values, that is, three to four days above the level a year. Air Quality gives each sampling point's annual mean beside the annual level, and its days above the 24-hour level, or above the 8-hour level for ozone.

## The EU Limit Values of Directive 2008/50/EC

The directive on ambient air quality sets, for the protection of human health, limit values of 40 µg/m³ for the annual mean of NO2 and of PM10 and 25 µg/m³ for that of PM2.5; an hourly limit value of 200 µg/m³ of NO2, not to be exceeded more than 18 times a calendar year; a daily limit value of 50 µg/m³ of PM10, not to be exceeded on more than 35 days a year; and, for ozone, a target value of 120 µg/m³ for the maximum daily 8-hour mean, not to be exceeded on more than 25 days a calendar year averaged over three years ([European Parliament and Council of the European Union (2008)](#ref-EPCEU2008a)). Air Quality counts the hours and days of the Year above each. The recast of 2024 sets limit values to be attained by 2030 closer to the WHO guideline levels, among them annual means of 10 µg/m³ of PM2.5 and 20 µg/m³ of PM10 and of NO2 ([European Parliament and Council of the European Union (2024)](#ref-EPCEU2024a)).

## Hours, Months and Days of Air Quality

Hour of the Day draws the mean of each pollutant at each hour, on weekdays and at weekends, over the sampling points; Daily Means draws the daily means of NO2 at each point through the year beside the WHO 24-hour level; Sampling Points by Month sets the points side by side month by month; Worst Days gives the ten days of the highest mean of PM2.5 over the sampling points, or of NO2 where no point measures PM2.5. A sampling point measures the air at its station only: a station by a road and one in a park of the same city measure different air.

## References

<a id="ref-EEA2026a"></a>European Environment Agency (2026). Air Quality Download Service. [eeadmz1-downloads-webapp.azurewebsites.net](https://eeadmz1-downloads-webapp.azurewebsites.net/)

<a id="ref-EPCEU2008a"></a>European Parliament and Council of the European Union (2008). Directive 2008/50/EC of the European Parliament and of the Council of 21 May 2008 on ambient air quality and cleaner air for Europe. *Official Journal of the European Union*, L 152, 1–44. [eur-lex.europa.eu/eli/dir/2008/50/oj](https://eur-lex.europa.eu/eli/dir/2008/50/oj)

<a id="ref-EPCEU2024a"></a>European Parliament and Council of the European Union (2024). Directive (EU) 2024/2881 of the European Parliament and of the Council of 23 October 2024 on ambient air quality and cleaner air for Europe (recast). *Official Journal of the European Union*, L 2024/2881. [eur-lex.europa.eu/eli/dir/2024/2881/oj](https://eur-lex.europa.eu/eli/dir/2024/2881/oj)

<a id="ref-WHO2021a"></a>World Health Organization (2021). *WHO global air quality guidelines: particulate matter (PM2.5 and PM10), ozone, nitrogen dioxide, sulfur dioxide and carbon monoxide*. Geneva: World Health Organization. [iris.who.int/handle/10665/345334](https://iris.who.int/handle/10665/345334)

## See Also
- [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Drinking Water](drinking-water.md) · [Urban Heat Island](urban-heat-island.md)
