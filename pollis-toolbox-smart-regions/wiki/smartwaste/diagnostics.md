# Smart Waste and Circular Economy — Diagnostics

## Days Without Readings of Wyndham's Bins

Wyndham City Council's record of its smart bins runs from 26 June 2018 to 3 May 2021 and gives the latest fullness of each bin on each day it reported ([Wyndham City Council (2023)](#ref-WCC2023a)). Of the 1,043 days of the record, 966 have a reading of some bin, and most bins have readings on 952 days; one general waste bin at Bendigo Bank Werribee, 1511202, has readings on 181 days only, from December 2019 to March 2021, each with the reason ALERT. Readings Check gives, for each bin, the days without a reading, the readings at the top of the scale, and the readings whose reason is ALERT; the data do not say what an alert is. A day without a reading hides any collection on it, and the falls of fullness across a gap of several days can join more than one collection.

## Collections Not Seen in the Readings

Bin Sensors of Smart Waste and Circular Economy infers a collection when the fullness of a bin falls between two consecutive readings; the data do not record collections. Two collections between the same two readings count as one, and a bin emptied and filled again to the same level by its next reading is not seen to be emptied. A bin whose fullness stays at 10 on several readings may have been full and overflowing, or emptied and filled again; the scale cannot say which. Fullness When Emptied gives how full the bins were at the last reading before each collection, and Fullness Through a Month draws a site's bins day by day, to see the readings behind the collections.

## Days With No Bin Due

On a day of Wyndham's record on which no bin has a reading at or above the level of Due At, Collection Route has no round to make and says so: at the bins' own thresholds, 22 days of the record with readings have no bin due. A Month of Rounds gives, for each day of a month, the sites due and the minutes of their round, writes 0 sites on the days with readings but no bin due, and no readings on the days without any reading; it counts the round of every site only on the days with readings.

## Sites Far from the Street Network

Collection Route snaps each site to the nearest node of the largest part of the street network in which every node reaches every other; a site whose bins stand in a park, a mall or a car park can lie some way from the nearest street open to vehicles in OpenStreetMap. Snapping Check gives each site's distance to its node, in metres, and the minutes to and from the Start Site; a distance of hundreds of metres, or minutes far larger than the neighbouring sites', points to a site snapped to the wrong street. The streets are read within 0.01 degrees of the sites, so a fastest path that would leave that box is not found.

## Months Missing from New York City's Tonnage

The monthly tonnage of New York City's Department of Sanitation has a row for each month and community district since 1990 ([New York City Department of Sanitation (2026)](#ref-NYCDS2026a)), but a stream can have no tons in some months: organics, in particular, have months with no tons. Months Reported lists, from the From Year, the months of the District without a row and the months with no tons of each stream. Waste Tonnage gives the number of months of each year, so that a year in progress, or a year with months missing, is not read as a whole year; the last month of the data is given beside the table.

## Flags and Breaks in Eurostat's Series

Eurostat marks some values with flags, among them b, a break in the time series, d, a definition that differs, e, an estimate, p, a provisional value, and i, a value imputed by Eurostat or other receiving agencies. A break means that the values before and after it are not fully comparable; a provisional value can change. Flags of the Data lists the flagged values of the Country in the tables of municipal waste ([Eurostat (2026d)](#ref-Eur2026d); [Eurostat (2026e)](#ref-Eur2026e)), and the table `packaging` keeps the flags of the packaging waste ([Eurostat (2026f)](#ref-Eur2026f)). The European Union is the aggregate EU27_2020. Countries ranks the countries in the last year with a value of the European Union, and a country without a value in that year is left out of it; Gap to the Targets uses the last year with a value of the Country.

## Eurostat's API

Municipal Waste and Circular Economy read Eurostat's tables through its SDMX 2.1 API when they run ([Eurostat (2026b)](#ref-Eur2026b)), and need the internet. Should Eurostat answer with something other than the table, the function `eurostat` of SmartRegions.jl stops with the message that the table has no column of places; running the tab again reads it anew.

## References

<a id="ref-Eur2026b"></a>Eurostat (2026b). API Getting Started: SDMX 2.1. [ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access/api-getting-started/sdmx2.1](https://ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access/api-getting-started/sdmx2.1)

<a id="ref-Eur2026d"></a>Eurostat (2026d). Municipal waste by waste management operations (env_wasmun). [ec.europa.eu/eurostat/databrowser/view/env_wasmun/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_wasmun/default/table)

<a id="ref-Eur2026e"></a>Eurostat (2026e). Recycling rate of municipal waste (cei_wm011). [ec.europa.eu/eurostat/databrowser/view/cei_wm011/default/table](https://ec.europa.eu/eurostat/databrowser/view/cei_wm011/default/table)

<a id="ref-Eur2026f"></a>Eurostat (2026f). Packaging waste by waste management operations (env_waspac). [ec.europa.eu/eurostat/databrowser/view/env_waspac/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_waspac/default/table)

<a id="ref-NYCDS2026a"></a>New York City Department of Sanitation (2026). DSNY Monthly Tonnage Data. [data.cityofnewyork.us/City-Government/DSNY-Monthly-Tonnage-Data/ebb7-mvp5](https://data.cityofnewyork.us/City-Government/DSNY-Monthly-Tonnage-Data/ebb7-mvp5)

<a id="ref-WCC2023a"></a>Wyndham City Council (2023). Wyndham Smart Bin Daily Fill level. [data.gov.au/data/dataset/wyndham-smart-bin-fill-level-historical](https://data.gov.au/data/dataset/wyndham-smart-bin-fill-level-historical)

## See Also
- [Overview](overview.md) · [Bin Sensors](bin-sensors.md) · [Collection Rounds](collection-rounds.md) · [Waste Tonnage](waste-tonnage.md) · [Municipal Waste](municipal-waste.md) · [Circular Economy](circular-economy.md) · [Decision Guide](decision-guide.md)
