# Extreme Temperature

## ERA5's Daily Temperatures

ERA5, the reanalysis of ECMWF in the Copernicus Climate Change Service, has a horizontal resolution of 31 km ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), and Open-Meteo's Historical Weather API serves it on a grid of 0.25° from 1940 ([Open-Meteo (2026)](#ref-Ope2026b)). The tab Extreme Heat and Frost of the panel Natural Hazards reads the daily highest and lowest temperature at 2 m with the function `era5_daily` of SmartRegions.jl, from From to To.

## The Indices of the ETCCDI

Indices of extremes now often focus on relative thresholds that describe the tails of the distributions of meteorological variables, and a subset of them is coordinated internationally so that studies from different parts of the world fit together ([Zhang et al. (2011)](#ref-ZAHJK...2011a)). The function `climate_indices` of SmartRegions.jl computes eight of them for each year with values on 350 days or more: summer days, tropical nights, frost days, ice days, the hottest day TXx, the coldest night TNn, and the warm and cold spell duration indices; the tab Extreme Heat and Frost of Natural Hazards gives their means over the first and the last years read.

## Thresholds of Each Day of the Calendar

The warm and cold spell duration indices count the days of spells of at least six days above the 90th percentile of the daily highest temperature of that day of the calendar, or below the 10th percentile of the daily lowest, over a base period, 1961 to 1990, each percentile taken over a window of five days centred on the day ([Zhang et al. (2011)](#ref-ZAHJK...2011a)). The function `calendar_percentile` of SmartRegions.jl computes these thresholds without the bootstrap the ETCCDI use for the years of the base period, so the tab Extreme Heat and Frost of Natural Hazards needs years that include 1961 to 1990.

## Spells of Heat and Cold

The function `spells` of SmartRegions.jl finds the spells of six days or more above or below the threshold of each day of the calendar, a day without a value ending a spell, as the warm and cold spell duration indices count them ([Zhang et al. (2011)](#ref-ZAHJK...2011a)). The Next Step The Longest Warm Spells of the tab Extreme Heat and Frost of Natural Hazards gives the ten longest, with their first day and their hottest day.

## Return Levels of the Hottest and Coldest Day

The tab Extreme Heat and Frost of Natural Hazards fits the generalized extreme-value distribution by probability-weighted moments ([Hosking, Wallis and Wood (1985)](#ref-HWW1985a)) to the TXx of the years, and to the opposite of their TNn, so that the coldest night is taken as the largest of its opposite, and gives their return levels of 10 to 100 years. The Next Step Return Levels Then and Now fits them to the first and the last 30 years apart, which takes each period as coming from one distribution.

## Trends of the Indices

The Next Step Trends of the Indices of the tab Extreme Heat and Frost of Natural Hazards applies Mann's nonparametric test against trend ([Mann (1945)](#ref-Man1945a)) and Sen's estimator of the slope, the median of the slopes of the pairs of points ([Sen (1968)](#ref-Sen1968a)), to each index, and gives the slope by decade.

## References

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-HWW1985a"></a>Hosking, J. R. M., Wallis, J. R. and Wood, E. F. (1985). Estimation of the Generalized Extreme-Value Distribution by the Method of Probability-Weighted Moments. *Technometrics*, 27(3), 251–261. [doi:10.1080/00401706.1985.10488049](https://doi.org/10.1080/00401706.1985.10488049)

<a id="ref-Man1945a"></a>Mann, H. B. (1945). Nonparametric Tests Against Trend. *Econometrica*, 13(3), 245–259. [doi:10.2307/1907187](https://doi.org/10.2307/1907187)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-Sen1968a"></a>Sen, P. K. (1968). Estimates of the Regression Coefficient Based on Kendall's Tau. *Journal of the American Statistical Association*, 63(324), 1379–1389. [doi:10.1080/01621459.1968.10480934](https://doi.org/10.1080/01621459.1968.10480934)

<a id="ref-ZAHJK...2011a"></a>Zhang, X., Alexander, L., Hegerl, G. C., Jones, P., Klein Tank, A., Peterson, T. C., Trewin, B. and Zwiers, F. W. (2011). Indices for monitoring changes in extremes based on daily temperature and precipitation data. *WIREs Climate Change*, 2(6), 851–870. [doi:10.1002/wcc.147](https://doi.org/10.1002/wcc.147)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [River Floods](river-floods.md) · [Landslides](landslides.md)
