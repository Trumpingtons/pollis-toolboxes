# Crop Evapotranspiration

## Reference Evapotranspiration

FAO-56 defines the reference evapotranspiration ET0 as the evapotranspiration of a hypothetical grass reference crop, and its FAO Penman-Monteith equation determines it from weather data, giving a standard to which the evapotranspiration of other periods, regions and crops can be compared and related ([Allen et al. (1998)](#ref-APRS1998a)). The tab Crop Water Need of Water Resources and Irrigation computes ET0 for each day of the season and of the same days of 1991 to 2020 with the function `reference_et` of SmartRegions.jl.

## The FAO Penman-Monteith Equation

The FAO Penman-Monteith equation of FAO-56 (equation 6) gives the daily reference evapotranspiration, in mm, from the net radiation at the crop surface, the soil heat flux, the mean air temperature at 2 m, the wind speed at 2 m, the saturation vapour pressure deficit, the slope of the vapour pressure curve and the psychrometric constant ([Allen et al. (1998)](#ref-APRS1998a)). For a day the soil heat flux beneath the grass reference surface is relatively small, and FAO-56 ignores it (equation 42). The function `reference_et` of SmartRegions.jl, which the tabs Crop Water Need and Soil Water Balance of Water Resources and Irrigation use, follows equation 6 with the steps of chapter 3 of FAO-56, and was checked against FAO-56's Example 18.

## Inputs From the ERA5 Reanalysis

The tabs Crop Water Need and Soil Water Balance of Water Resources and Irrigation read the daily weather of ERA5 ([Hersbach et al. (2020)](#ref-HBBHH...2020a)) at the place through Open-Meteo's Historical Weather API ([Zippenfenig (2024)](#ref-Zip2024a); [Open-Meteo (2026)](#ref-Ope2026b)), with the function `era5_daily` of SmartRegions.jl: the highest and lowest temperature at 2 m, the mean dew point, the mean wind speed at 10 m, the sum of the shortwave radiation and the mean surface pressure. FAO-56 takes the actual vapour pressure as the saturation vapour pressure at the dew point (equation 14), computed by the function `vapour_pressure`; the psychrometric constant from the pressure (equation 8); and the wind speed at 2 m from a speed measured higher by a logarithmic profile (equation 47), computed by the function `wind_2m` ([Allen et al. (1998)](#ref-APRS1998a)).

## Net Radiation

FAO-56 computes the extraterrestrial radiation of a day from the latitude and the day of the year (equation 21), the clear-sky solar radiation from it and the elevation (equation 37), the net shortwave radiation from the solar radiation with an albedo of 0.23 for the grass reference crop (equation 38), the net longwave radiation from the temperatures, the actual vapour pressure and the ratio of the solar radiation to the clear-sky radiation (equation 39), and the net radiation as their difference (equation 40) ([Allen et al. (1998)](#ref-APRS1998a)). The function `reference_et` of SmartRegions.jl follows these equations, with the function `extraterrestrial_radiation` for equation 21; the tabs Crop Water Need and Soil Water Balance of Water Resources and Irrigation give it ERA5's surface pressure, and the elevation of equation 37 comes from the pressure by inverting equation 7, which gives the atmospheric pressure from the elevation.

## The Single Crop Coefficient

FAO-56 obtains the evapotranspiration of a crop under standard conditions, ETc, by multiplying the reference evapotranspiration by a crop coefficient Kc (equation 56), which takes the values of a table for the initial, mid-season and end of the late stages, is constant through the initial and mid-season stages, and changes linearly through the development and late stages (equation 66) ([Allen et al. (1998)](#ref-APRS1998a)). The function `crop_coefficient` of SmartRegions.jl gives the Kc of each day after sowing from the Kc Initial, Kc Mid and Kc End and the lengths of the four stages of Crop Water Need in Water Resources and Irrigation; the Next Step Water Use by Stage gives the dates and the water of each stage.

## Crop Water Use Against the Rain

The tab Crop Water Need of Water Resources and Irrigation sets the crop's water use ETc of each month of the season against the rain of ERA5 at the place, and the whole season against the same days of each year from 1991 to 2020, moved to each year. The difference between ETc and the rain is not the water that irrigation must give: part of the rain runs off or drains below the roots, and the soil holds water from before the season; the tab Soil Water Balance follows the water of the root zone day by day, and the wiki Soil Water Balance describes it. The Next Step Need Against the Normal draws ETc less the rain, summed from sowing, this season and in each year of 1991 to 2020.

## Standard Conditions

FAO-56's crop evapotranspiration under standard conditions is that of a disease-free, well-fertilised crop, grown in large fields under optimum soil water conditions, and achieving full production under the given climate; water stress, salinity, a sparse cover or poor management lower it ([Allen et al. (1998)](#ref-APRS1998a)). The tab Crop Water Need of Water Resources and Irrigation gives the crop's water use under standard conditions; Soil Water Balance lowers it by the water stress coefficient when the root zone runs short.

## References

<a id="ref-APRS1998a"></a>Allen, R. G., Pereira, L. S., Raes, D. and Smith, M. (1998). *Crop Evapotranspiration: Guidelines for Computing Crop Water Requirements*. Rome: FAO Irrigation and Drainage Paper 56. [www.fao.org/4/x0490e/x0490e00.htm](https://www.fao.org/4/x0490e/x0490e00.htm)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-Zip2024a"></a>Zippenfenig, P. (2024). Open-Meteo.com Weather API. [doi:10.5281/zenodo.7970649](https://doi.org/10.5281/zenodo.7970649)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Soil Water Balance](soil-water-balance.md) · [Drought Index](drought-index.md)
