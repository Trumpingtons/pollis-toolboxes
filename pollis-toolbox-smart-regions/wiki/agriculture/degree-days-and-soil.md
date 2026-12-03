# Degree-Days and Soil

## Growing Degree-Days

Growing degree-days, or thermal time, sum day by day the heat above a base temperature below which a crop is taken not to develop, and are used to describe and predict the development of crops. McMaster and Wilhelm showed that the same equation, the daily mean of the highest and lowest temperature less the base temperature, is computed in two ways that give different sums when the lowest temperature falls below the base ([McMaster and Wilhelm (1997)](#ref-MW1997a)). The tab Growing Season of Precision Agriculture computes them with the function `degree_days` of SmartRegions.jl.

## The Two Methods of McMaster and Wilhelm

In the first method of McMaster and Wilhelm, the daily mean of the highest and lowest temperature is taken first, and the day counts zero when it is below the base; in the second, each of the highest and lowest temperatures is set to the base when it is below it before the mean is taken ([McMaster and Wilhelm (1997)](#ref-MW1997a)). The second gives more degree-days on days when the lowest temperature is below the base and the highest above it. The Method of the tab Growing Season of Precision Agriculture chooses between them, 1 or 2.

## The Base Temperature

The base temperature of growing degree-days is the temperature below which the crop is taken not to develop ([McMaster and Wilhelm (1997)](#ref-MW1997a)), and is set for the crop studied. The Base of the tab Growing Season of Precision Agriculture is 0 °C by default; the sums of 500, 1000, 1500 and 2000 degree-days in the Next Step When the Sums Were Reached are reached later with a higher base.

## ERA5

ERA5 is the reanalysis of the global atmosphere, land surface and ocean waves that the European Centre for Medium-Range Weather Forecasts produces within the Copernicus Climate Change Service, with hourly output at a horizontal resolution of 31 km ([Hersbach et al. (2020)](#ref-HBBHH...2020a)). Open-Meteo's Historical Weather API ([Zippenfenig (2024)](#ref-Zip2024a)) gives it without an account on a grid of 0.25°, from 1940, updated daily with a delay of five days ([Open-Meteo (2026)](#ref-Ope2026b)). The function `era5_daily` of SmartRegions.jl reads the daily highest and lowest temperature at 2 m and the precipitation at a point through that API and keeps them in the folder agriculture. The tab Growing Season of Precision Agriculture reads the days from 1990 to the Harvest.

## A Season Against the Years 1991 to 2020

The tab Growing Season of Precision Agriculture sets the season from the Sowing to the Harvest beside the same days of each of the thirty years from 1991 to 2020, moved to each year: month by month, the degree-days, the rain, the days with a lowest temperature below 0 °C and the days with a highest temperature of 30 °C or more, against their mean over the thirty years. For the whole season it gives how many of the thirty years had fewer degree-days. The Next Steps Degree-Days Against the Normal and Rain Against the Normal draw the sums day by day, with the lowest and highest of the thirty years for the degree-days.

## SoilGrids

SoilGrids produces maps of soil properties for the entire globe on cells of 250 m with machine learning, from soil observations at about 240,000 locations and over 400 environmental covariates, for soil organic carbon, total nitrogen, coarse fragments, pH in water, cation exchange capacity, bulk density and the texture fractions, at six standard depths down to 200 cm, with a quantification of the spatial uncertainty of each prediction ([Poggio et al. (2021)](#ref-PSBHK...2021a)). ISRIC serves the maps without an account as Web Coverage Services ([ISRIC – World Soil Information (2026)](#ref-ISRIC2026a)). The tab Soil of the Field of Precision Agriculture reads them with the function `soilgrids` of SmartRegions.jl.

## The Uncertainty of SoilGrids

For each property and depth, SoilGrids gives the mean of the prediction and its 0.05 and 0.95 quantiles ([ISRIC – World Soil Information (2026)](#ref-ISRIC2026a)), and Poggio and colleagues found its spatial uncertainty large where soil observations are few ([Poggio et al. (2021)](#ref-PSBHK...2021a)). The tab Soil of the Field of Precision Agriculture gives the mean of the cells' predicted means, and the Next Step Uncertainty of the Predictions gives, for every property and depth, the lowest and highest of the cells' means beside the mean of their 0.05 and 0.95 quantiles.

## The Soil Texture Class

The Soil Survey Manual of the United States Department of Agriculture defines the classes of soil texture by the shares of sand, silt and clay of the fine earth, shown in the soil texture triangle ([Soil Science Division Staff (2017)](#ref-SSDS2017a)). The function `texture_class` of SmartRegions.jl gives the class of a share of sand, silt and clay, after scaling the three to sum to 100. The tab Soil of the Field of Precision Agriculture gives the class at each depth from the mean shares of SoilGrids, and the Next Step Texture Class of Each Cell gives it for each cell of the top 5 cm.

## References

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-ISRIC2026a"></a>ISRIC – World Soil Information (2026). SoilGrids: Web Coverage Services. [maps.isric.org](https://maps.isric.org/)

<a id="ref-MW1997a"></a>McMaster, G. S. and Wilhelm, W. W. (1997). Growing degree-days: one equation, two interpretations. *Agricultural and Forest Meteorology*, 87(4), 291–300. [doi:10.1016/s0168-1923(97)00027-0](https://doi.org/10.1016/s0168-1923(97)00027-0)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-PSBHK...2021a"></a>Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E. and Rossiter, D. (2021). SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty. *SOIL*, 7(1), 217–240. [doi:10.5194/soil-7-217-2021](https://doi.org/10.5194/soil-7-217-2021)

<a id="ref-SSDS2017a"></a>Soil Science Division Staff (2017). Soil Survey Manual. [www.nrcs.usda.gov/resources/guides-and-instructions/soil-survey-manual](https://www.nrcs.usda.gov/resources/guides-and-instructions/soil-survey-manual)

<a id="ref-Zip2024a"></a>Zippenfenig, P. (2024). Open-Meteo.com Weather API. [doi:10.5281/zenodo.7970649](https://doi.org/10.5281/zenodo.7970649)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
