# Soil Water Balance

## The Root Zone as a Reservoir

FAO-56 follows the water of a crop's root zone day by day as a depletion, the water missing below field capacity: rain less runoff, irrigation and capillary rise from the groundwater table lower it, and the crop's evapotranspiration and the water lost by deep percolation raise it (equation 85); it lies between zero, at field capacity, and the total available water (equation 86) ([Allen et al. (1998)](#ref-APRS1998a)). The tab Soil Water Balance of Water Resources and Irrigation computes it for each day of the season with the function `soil_water_balance` of SmartRegions.jl, from ERA5's rain and the crop's evapotranspiration of the tab Crop Water Need.

## Total and Readily Available Water

The total available water of the root zone is the difference between the water content at field capacity and at the wilting point over the rooting depth (equation 82), and the readily available water, the fraction p of it that a crop can extract from the root zone without suffering water stress (equation 83) ([Allen et al. (1998)](#ref-APRS1998a)). The tab Soil Water Balance of Water Resources and Irrigation sums the total available water over the depths of SoilGrids within the Root Depth, each depth weighted by the thickness of it the roots reach, and takes the readily available water as the Depletion Fraction times it; the Next Step Water Held by Each Layer gives the water of each depth.

## Water Held at Field Capacity and Wilting Point

Saxton and Rawls developed equations of the water a soil holds at given tensions from its texture and organic matter alone, from the USDA soil database ([Saxton and Rawls (2006)](#ref-SR2006a)). The function `available_water` of SmartRegions.jl computes with them the water content at 33 kPa, taken as field capacity, and at 1500 kPa, the permanent wilting point, from the sand and clay of the mineral soil and its organic matter. The tab Soil Water Balance of Water Resources and Irrigation gives it SoilGrids 2.0's predicted sand, clay and organic carbon at each depth ([Poggio et al. (2021)](#ref-PSBHK...2021a)), within 125 m of the place.

## The Water Stress Coefficient

When the depletion of the root zone exceeds the readily available water, FAO-56 lowers the crop's evapotranspiration by a water stress coefficient Ks, which falls linearly from 1 at the readily available water to 0 at the total available water (equation 84), the actual evapotranspiration being Ks times Kc times ET0 (equation 81) ([Allen et al. (1998)](#ref-APRS1998a)). The tab Soil Water Balance of Water Resources and Irrigation counts the days of the season on which Ks is below 1 without irrigation, gives its lowest value, and the actual evapotranspiration against the crop's water use under standard conditions.

## Deep Percolation

FAO-56 assumes that the water content of the root zone cannot exceed field capacity after heavy rain or irrigation: the water above it is lost the same day by deep percolation, after the day's evapotranspiration (equation 88) ([Allen et al. (1998)](#ref-APRS1998a)). The tab Soil Water Balance of Water Resources and Irrigation gives the water drained below the roots through the season, without and with irrigation.

## Irrigation at the Readily Available Water

To avoid water stress, FAO-56 applies irrigation before or at the moment when the readily available water is depleted, and, to avoid losses by deep percolation, a net depth of irrigation no larger than the depletion of the root zone ([Allen et al. (1998)](#ref-APRS1998a)). With irrigation, the function `soil_water_balance` of SmartRegions.jl refills the root zone to field capacity on each day its depletion reaches the readily available water. The tab Soil Water Balance of Water Resources and Irrigation gives the number of irrigations and their total depth, in mm and in m³ a hectare; the Next Step Irrigation Dates gives each date and depth, and Depletion of the Root Zone draws the depletion without and with irrigation.

## Irrigation of the Same Season in 1991 to 2020

The tab Soil Water Balance of Water Resources and Irrigation runs the same balance, with irrigation, for the same days of each year from 1991 to 2020, with the same soil and crop, and gives the median, lowest and highest irrigation those seasons needed, and how many needed less than the season studied. The thirty seasons differ only by ERA5's weather.

## References

<a id="ref-APRS1998a"></a>Allen, R. G., Pereira, L. S., Raes, D. and Smith, M. (1998). *Crop Evapotranspiration: Guidelines for Computing Crop Water Requirements*. Rome: FAO Irrigation and Drainage Paper 56. [www.fao.org/4/x0490e/x0490e00.htm](https://www.fao.org/4/x0490e/x0490e00.htm)

<a id="ref-PSBHK...2021a"></a>Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E. and Rossiter, D. (2021). SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty. *SOIL*, 7(1), 217–240. [doi:10.5194/soil-7-217-2021](https://doi.org/10.5194/soil-7-217-2021)

<a id="ref-SR2006a"></a>Saxton, K. E. and Rawls, W. J. (2006). Soil Water Characteristic Estimates by Texture and Organic Matter for Hydrologic Solutions. *Soil Science Society of America Journal*, 70(5), 1569–1578. [doi:10.2136/sssaj2005.0117](https://doi.org/10.2136/sssaj2005.0117)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Crop Evapotranspiration](crop-evapotranspiration.md) · [Drought Index](drought-index.md)
