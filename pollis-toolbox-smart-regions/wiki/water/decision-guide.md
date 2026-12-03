# Water Resources and Irrigation — Decision Guide

## Which Tab of Water Resources and Irrigation to Use

| Question | Tab | Data |
|---|---|---|
| How much water does a crop use through a season, stage by stage, and how much more than the rain gives, against 1991 to 2020? | Crop Water Need | ERA5 ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), through Open-Meteo ([Open-Meteo (2026)](#ref-Ope2026b)) |
| When does the crop run short of water without irrigation, and how much irrigation would keep it unstressed? | Soil Water Balance | ERA5, and SoilGrids 2.0 ([Poggio et al. (2021)](#ref-PSBHK...2021a)) |
| How dry were the last months against 1991 to 2020, and which were the dry spells of the past? | Drought Index | ERA5's rain since 1981 |
| How does an aquifer rise and fall through the year, and has its level a trend? | Groundwater Levels | France's groundwater levels, through Hub'Eau ([Hub'Eau (2026b)](#ref-Hub2026b)) |
| How low does a river fall each year, how often, and how does a year compare? | River Low Flows | France's river flows, through Hub'Eau ([Hub'Eau (2026c)](#ref-Hub2026c)) |
| How much water is drawn around a place each year, for irrigation and other uses, from groundwater or rivers? | Water Withdrawals | The national register of water withdrawals, through Hub'Eau ([Hub'Eau (2026d)](#ref-Hub2026d)) |

## Choosing the Place of Water Resources and Irrigation

The Longitude and Latitude of Water Resources and Irrigation set the place: the point whose weather Crop Water Need, Soil Water Balance and Drought Index read, and whose soil Soil Water Balance reads, anywhere ERA5 and SoilGrids cover, and the centre of the square in which Groundwater Levels, River Low Flows and Water Withdrawals look for wells, gauges and water works, in France. ERA5's weather is that of a region of some 30 km ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), so moving the place by a few kilometres changes little in the first three tabs.

## Choosing the Crop Coefficients of Crop Water Need and Soil Water Balance

FAO-56 lists the crop coefficients of the initial, mid-season and late stages of common crops, those of the mid-season and late stages for a sub-humid climate with calm to moderate wind, and the lengths of their four stages by date of planting and region ([Allen et al. (1998)](#ref-APRS1998a)). The defaults of Crop Water Need and Soil Water Balance in Water Resources and Irrigation are those of grain maize sown in April: Kc Initial 0.3, FAO-56's value for cereals, Kc Mid 1.20, and Kc End 0.35 for grain harvested after drying in the field, with stages of 30, 40, 50 and 30 days, FAO-56's lengths for grain maize sown in April in Spain or California. Another crop takes the Kc Initial, Kc Mid and Kc End and the four lengths of its own row of FAO-56's tables, and the Sowing date of the season to study.

## Choosing the Root Depth and Depletion Fraction of Soil Water Balance

FAO-56 gives for each crop a range of maximum effective rooting depth, the smaller values for scheduling irrigation and the larger for modelling soil water stress or rain-fed conditions, and a depletion fraction p for an evapotranspiration of about 5 mm a day; for grain maize, 1.0 to 1.7 m and 0.55 ([Allen et al. (1998)](#ref-APRS1998a)). The Root Depth of Soil Water Balance in Water Resources and Irrigation sets how much of SoilGrids' profile the roots reach, and so the total available water; the Depletion Fraction sets the readily available water, at which the tab irrigates.

## Choosing the Scale of Drought Index

The moisture of the soil responds to a shortfall of rain over a short time, and groundwater, the flow of rivers and the water stored in reservoirs over longer times: an SPI of 1 or 2 months suits meteorological drought, of 1 to 6 months agricultural drought, and of 6 to 24 months or more hydrological drought ([Svoboda, Hayes and Wood (2012)](#ref-SHW2012a)). The Scale of Drought Index in Water Resources and Irrigation offers 1, 3, 6 and 12 months, and the Next Step Four Scales Side by Side shows the four for the last twelve months.

## Choosing the Well and Radius of Groundwater Levels

The Radius of Groundwater Levels in Water Resources and Irrigation sets the half side of the square, in km, in which the tab looks for wells of France's network of groundwater levels ([Hub'Eau (2026b)](#ref-Hub2026b)). With no Well, the tab takes the well within it that was measured in the last year with the most measurements; the Next Step Wells Around the Place maps the others with their number of measurements and aquifer, and the code of one of them can be given as the Well, to follow another aquifer or a well nearer the place.

## Choosing the Gauge and Radius of River Low Flows

The QMNA5 needs long series, of more than 25 years, to be computed reliably ([Lang (2017)](#ref-Lan2017a)). With no Gauge, the tab River Low Flows of Water Resources and Irrigation takes the nearest gauge in service within the Radius that opened 30 years ago or more; a gauge's code, as M104161010, can be given as the Gauge to read another river, and the Radius widened when no gauge within it has so long a record.

## Choosing the Radius of Water Withdrawals

The Radius of Water Withdrawals in Water Resources and Irrigation sets the half side of the square, in km, in which the tab sums the volumes of the water works of the national register of water withdrawals ([Hub'Eau (2026d)](#ref-Hub2026d)). A small square shows the works around a farm or a village; a larger one, the withdrawals that draw on the same aquifer or river over a region, and reads more pages of the API.

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Crop Evapotranspiration](crop-evapotranspiration.md) · [Soil Water Balance](soil-water-balance.md) · [Drought Index](drought-index.md) · [Groundwater Trends](groundwater-trends.md) · [Low Flows](low-flows.md) · [Water Withdrawals](water-withdrawals.md)
