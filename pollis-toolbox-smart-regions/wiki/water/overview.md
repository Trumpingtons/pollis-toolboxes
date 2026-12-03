# Water Resources and Irrigation — Overview

## Water for Crops and the Water Resources of a Region

The panel Water Resources and Irrigation looks at the water of a place from two sides: the water a crop needs through a season, against the rain and the water its soil holds, and the water resources of the region around it, its rain, aquifers and rivers, and the water drawn from them. Its six tabs, Crop Water Need, Soil Water Balance, Drought Index, Groundwater Levels, River Low Flows and Water Withdrawals, read open data that needs no account: the weather of the ERA5 reanalysis ([Hersbach et al. (2020)](#ref-HBBHH...2020a)) through Open-Meteo ([Open-Meteo (2026)](#ref-Ope2026b)) and the soil of SoilGrids ([Poggio et al. (2021)](#ref-PSBHK...2021a)) anywhere, and France's groundwater levels, river flows and water withdrawals through Hub'Eau ([Hub'Eau (2026b)](#ref-Hub2026b); [Hub'Eau (2026c)](#ref-Hub2026c); [Hub'Eau (2026d)](#ref-Hub2026d)).

## The Water a Crop Uses

FAO Irrigation and Drainage Paper 56 gives a procedure for computing the evapotranspiration of a reference grass surface from meteorological data by the FAO Penman-Monteith equation, and the evapotranspiration of a crop from it by crop coefficients that follow the crop's stages of growth ([Allen et al. (1998)](#ref-APRS1998a)). The tab Crop Water Need of Water Resources and Irrigation follows it day by day through a season, from ERA5's daily weather, and sets the crop's water use against the rain and against the same days of each year from 1991 to 2020; the wiki Crop Evapotranspiration describes it.

## The Water a Soil Holds for a Crop

FAO-56 follows the water of a crop's root zone day by day as a depletion below field capacity, which rain and irrigation lower and evapotranspiration and percolation raise; once the depletion passes the readily available water, the crop's evapotranspiration falls by a water stress coefficient ([Allen et al. (1998)](#ref-APRS1998a)). Saxton and Rawls give the water a soil holds at field capacity and at the wilting point from its sand, clay and organic matter ([Saxton and Rawls (2006)](#ref-SR2006a)). The tab Soil Water Balance of Water Resources and Irrigation joins the two with SoilGrids' predictions of the soil at the place; the wiki Soil Water Balance describes it.

## Drought as a Shortfall of Rain

McKee, Doesken and Kleist found that decision makers needed current conditions expressed as a probability, a deficit of water and a share of the average, over time scales that matter for the different supplies of water ([McKee, Doesken and Kleist (1993)](#ref-MDK1993a)). Their Standardised Precipitation Index is based on the probability of the precipitation over a time scale, and is used in research or operations in more than 70 countries ([Svoboda, Hayes and Wood (2012)](#ref-SHW2012a)). The tab Drought Index of Water Resources and Irrigation computes it from ERA5's rain since 1981; the wiki Drought Index describes it.

## Groundwater Levels and Their Trends

Hub'Eau's API of piezometry gives the levels of the water in France's aquifers from ADES, the national portal of groundwater data, in metres above the French levelling datum (NGF) ([Hub'Eau (2026b)](#ref-Hub2026b)). Mann's test of a trend against time ([Mann (1945)](#ref-Man1945a)), with the statistic of Kendall's rank correlation ([Kendall (1975)](#ref-Ken1975a)), and Sen's slope, the median of the slopes between pairs of points ([Sen (1968)](#ref-Sen1968a)), are nonparametric; Hirsch, Slack and Smith built on them a seasonal Kendall test and slope estimator for monthly series of water quality, which are often non-normal and seasonal ([Hirsch, Slack and Smith (1982)](#ref-HSS1982a)). The tab Groundwater Levels of Water Resources and Irrigation applies them to the yearly mean level of a well; the wiki Groundwater Trends describes it.

## Low Flows of Rivers

Smakhtin reviewed the hydrology of low flows, among them the indices that describe the low flows of a river, the flow-duration curve and the frequency of the yearly minimum flows ([Smakhtin (2001)](#ref-Sma2001a)). In France, the lowest monthly mean flow of a year that is reached once in five dry years, the QMNA5, and a tenth of the mean flow are the statistical indicators of low flows that the regulation on water defines ([Lang (2017)](#ref-Lan2017a)). The tab River Low Flows of Water Resources and Irrigation computes them from the daily flows of a gauge read through Hub'Eau's API of hydrometry ([Hub'Eau (2026c)](#ref-Hub2026c)); the wiki Low Flows describes them.

## Water Drawn From the Resource

Hub'Eau's API of water withdrawals gives the yearly volumes drawn directly from the water resource in France, by place and by category of use, from the national register of water withdrawals (BNPE), built from the fees that the water agencies and offices levy on them ([Hub'Eau (2026d)](#ref-Hub2026d)). The tab Water Withdrawals of Water Resources and Irrigation sums them around the place by use and by source; the wiki Water Withdrawals describes the register.

## How the Tabs of Water Resources and Irrigation Fit Together

The moisture of the soil responds to a shortfall of rain over a short time, while groundwater, the flow of rivers and the water stored in reservoirs reflect a shortfall over longer times ([Svoboda, Hayes and Wood (2012)](#ref-SHW2012a)). The tabs of Water Resources and Irrigation follow that order: Crop Water Need and Soil Water Balance look at a season, Drought Index at scales of 1 to 12 months, Groundwater Levels and River Low Flows at years and decades, and Water Withdrawals at the water drawn from the aquifers and rivers each year. The Next Step Irrigation and the Summer's Rain of Water Withdrawals sets the volume drawn for irrigation each year beside ERA5's rain of April to September at the place.

## See Also
- [Factsheet](factsheet.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Crop Evapotranspiration](crop-evapotranspiration.md) · [Soil Water Balance](soil-water-balance.md) · [Drought Index](drought-index.md) · [Groundwater Trends](groundwater-trends.md) · [Low Flows](low-flows.md) · [Water Withdrawals](water-withdrawals.md)
