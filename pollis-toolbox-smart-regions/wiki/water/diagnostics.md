# Water Resources and Irrigation — Diagnostics

## The Weather of ERA5's Cell, Not of the Field

ERA5 has a horizontal resolution of 31 km ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), and Open-Meteo gives it on a grid of 0.25° ([Open-Meteo (2026)](#ref-Ope2026b)). The tabs Crop Water Need, Soil Water Balance and Drought Index of Water Resources and Irrigation therefore read the weather of the region around the place, not of the field: rain from a local storm, or a frost hollow, is not in it. The Next Step Days Without Weather of Crop Water Need counts the days of the season and of the thirty normal years without a reference evapotranspiration, and Months of Rain of Drought Index the months with days missing.

## The Last Days of ERA5

Open-Meteo updates ERA5 daily with a delay of five days ([Open-Meteo (2026)](#ref-Ope2026b)), and the function `era5_daily` of SmartRegions.jl leaves the days ERA5 has not reached yet without a value. The tab Drought Index of Water Resources and Irrigation ends its series at the last month that ended 10 days ago or more, so that the last month is whole; a season of Crop Water Need or Soil Water Balance that runs to the last few days has days without a reference evapotranspiration, which Days Without Weather counts.

## Wind at 10 m Brought to 2 m

The FAO Penman-Monteith equation needs the wind speed at 2 m above the ground, and FAO-56 gives a logarithmic profile to convert a speed measured at another height over a short grass surface (equation 47) ([Allen et al. (1998)](#ref-APRS1998a)). ERA5's daily wind of Open-Meteo is at 10 m ([Open-Meteo (2026)](#ref-Ope2026b)), and the tabs Crop Water Need and Soil Water Balance of Water Resources and Irrigation bring it to 2 m by that equation, through the function `wind_2m` of SmartRegions.jl.

## Soil Water From SoilGrids' Predictions

SoilGrids 2.0 predicts soil properties on cells of 250 m at six depths, with a quantification of the uncertainty of each prediction ([Poggio et al. (2021)](#ref-PSBHK...2021a)). The tab Soil Water Balance of Water Resources and Irrigation takes the mean of the predictions within 125 m of the place, not a measurement of the field, and turns its sand, clay and organic matter into the water held at field capacity and at the wilting point by the equations of Saxton and Rawls ([Saxton and Rawls (2006)](#ref-SR2006a)). SoilGrids predicts organic carbon, and the tab takes the organic matter as 1.724 times it, the factor that assumes organic matter to be 58% carbon. The Next Step Water Held by Each Layer shows the sand, clay and water of each depth and the mm of each within the roots.

## The Depletion Fraction Held Constant

FAO-56 gives the fraction p of the total available water that a crop takes up without stress for an evapotranspiration of about 5 mm a day, with a numerical approximation that raises it when the evapotranspiration is lower and lowers it when higher, and notes that a constant value is often used for a growing period ([Allen et al. (1998)](#ref-APRS1998a)). The tab Soil Water Balance of Water Resources and Irrigation keeps the Depletion Fraction constant through the season.

## Runoff and Capillary Rise Left Out

In FAO-56's daily water balance of the root zone (equation 85), the rain less the runoff from the soil surface, the irrigation and the capillary rise from the groundwater table lower the depletion, and the crop's evapotranspiration and the water lost by deep percolation raise it ([Allen et al. (1998)](#ref-APRS1998a)). The function `soil_water_balance` of SmartRegions.jl, which the tab Soil Water Balance of Water Resources and Irrigation uses, leaves out runoff and capillary rise: all the rain enters the root zone, and none comes up from a water table. The root zone starts the season at field capacity.

## Years of a Well Measured on Few Days

A well of France's network may be measured every day in some years and seldom in others. The tab Groundwater Levels of Water Resources and Irrigation computes the trend of the yearly mean level from the years measured on 300 days or more, so that a year measured only in one season does not stand for the whole year. The Next Step Gaps in the Record lists the years left out and the longest gaps between measurements.

## Validated and Provisional Flows

The daily mean flows of Hub'Eau's API of hydrometry ([Hub'Eau (2026c)](#ref-Hub2026c)) each carry a status, such as raw, corrected, pre-validated or validated data. The tab River Low Flows of Water Resources and Irrigation uses every flow, whatever its status, and computes the low flows of the calendar years with a flow on every day; the Next Step Years Left Out and Status lists the years left out and the number of days of each status.

## Declared Volumes of Water Withdrawals

The national register of water withdrawals is built from the fees that the water agencies and offices levy on withdrawals, so the volumes of uses exempt from the fee are not known, and small volumes are little known, those below 10,000 m³ not being declared for the fee ([Hub'Eau (2026d)](#ref-Hub2026d)). The tab Water Withdrawals of Water Resources and Irrigation sums the declared volumes; the Next Step Status of the Volumes counts the volumes by status and the works that have a volume in some years only.

## References

<a id="ref-APRS1998a"></a>Allen, R. G., Pereira, L. S., Raes, D. and Smith, M. (1998). *Crop Evapotranspiration: Guidelines for Computing Crop Water Requirements*. Rome: FAO Irrigation and Drainage Paper 56. [www.fao.org/4/x0490e/x0490e00.htm](https://www.fao.org/4/x0490e/x0490e00.htm)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-Hub2026c"></a>Hub'Eau (2026c). API Hydrométrie. [hubeau.eaufrance.fr/page/api-hydrometrie](https://hubeau.eaufrance.fr/page/api-hydrometrie)

<a id="ref-Hub2026d"></a>Hub'Eau (2026d). API Prélèvements en eau. [hubeau.eaufrance.fr/page/api-prelevements-eau](https://hubeau.eaufrance.fr/page/api-prelevements-eau)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-PSBHK...2021a"></a>Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E. and Rossiter, D. (2021). SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty. *SOIL*, 7(1), 217–240. [doi:10.5194/soil-7-217-2021](https://doi.org/10.5194/soil-7-217-2021)

<a id="ref-SR2006a"></a>Saxton, K. E. and Rawls, W. J. (2006). Soil Water Characteristic Estimates by Texture and Organic Matter for Hydrologic Solutions. *Soil Science Society of America Journal*, 70(5), 1569–1578. [doi:10.2136/sssaj2005.0117](https://doi.org/10.2136/sssaj2005.0117)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Decision Guide](decision-guide.md) · [Crop Evapotranspiration](crop-evapotranspiration.md) · [Soil Water Balance](soil-water-balance.md) · [Drought Index](drought-index.md) · [Groundwater Trends](groundwater-trends.md) · [Low Flows](low-flows.md) · [Water Withdrawals](water-withdrawals.md)
