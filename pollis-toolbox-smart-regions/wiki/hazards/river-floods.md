# River Floods

## GloFAS's Daily Discharge

The Global Flood Awareness System, GloFAS, is based on distributed hydrological simulation of numerical weather predictions with global coverage ([Alfieri et al. (2013)](#ref-ABDKM...2013a)); its river discharge reanalysis couples the surface and sub-surface runoff of the land surface model of ERA5 with the LISFLOOD hydrological and channel routing model, on a global grid at a daily time step ([Harrigan et al. (2020)](#ref-HZAPS...2020a)). Open-Meteo's Flood API serves the simulated discharge of GloFAS version 4 at 5 km from 1984 ([Open-Meteo (2026)](#ref-Ope2026c)), and the tab River Floods of the panel Natural Hazards reads it with the function `glofas_discharge` of SmartRegions.jl.

## Annual Maxima

The tab River Floods of Natural Hazards takes, with the function `annual_maxima` of SmartRegions.jl, the largest daily discharge of each year, leaving out the years with values on fewer than 90% of their days. A year starts in January, or with Year Starts In set to October in October, a water year of October to September named by the year it starts in; the tab needs ten years or more.

## L-Moments

L-moments are expectations of certain linear combinations of order statistics; being linear functions of the data, they are less affected by sampling variability than conventional moments, more robust to outliers, and enable more secure inferences from small samples ([Hosking (1990)](#ref-Hos1990a)). The function `lmoments` of SmartRegions.jl gives the first three sample L-moments and the L-skewness from the unbiased estimators of the probability-weighted moments, and the tab River Floods of Natural Hazards fits both distributions from them.

## The Gumbel and GEV Distributions

Hosking, Wallis and Wood estimate the generalized extreme-value (GEV) distribution by the method of probability-weighted moments ([Hosking, Wallis and Wood (1985)](#ref-HWW1985a)), and the Gumbel distribution is fitted by L-moments in the same way ([Hosking (1990)](#ref-Hos1990a)). The functions `gumbel_fit` and `gev_fit` of SmartRegions.jl give their parameters; the shape of the GEV keeps the sign of Hosking, Wallis and Wood, negative for an upper tail heavier than the Gumbel distribution's and positive for a bounded one, and the tab River Floods of Natural Hazards prints both fits.

## Return Levels and Return Periods

A return level of T years is the annual peak exceeded on average once in T years, and the return period of a peak is the number of years in which it is exceeded once on average. The functions `return_level` and `return_period` of SmartRegions.jl give them from a Gumbel or GEV fit, and the tab River Floods of Natural Hazards gives the levels of 2 to 100 years and the return periods of the five largest peaks.

## Plotting Positions

Gringorten obtains a plotting rule for the ordered observations of a sample from a double exponential distribution, (i − 0.44)/(n + 0.12) for the observation of order i of n ([Gringorten (1963)](#ref-Gri1963a)). The function `empirical_return_period` of SmartRegions.jl gives the return period of each peak by this rule, and the Next Step The Fits Against the Peaks of River Floods of Natural Hazards puts the peaks at these periods beside the Gumbel and GEV fits.

## Trend in the Peaks

Mann gives a nonparametric test against trend ([Mann (1945)](#ref-Man1945a)), and Sen a robust estimator of a regression coefficient, the median of the slopes of the pairs of points, based on Kendall's tau ([Sen (1968)](#ref-Sen1968a)). The Next Step Trend in the Annual Peaks of River Floods of Natural Hazards applies both to the annual peaks; the fits of the tab take the peaks as coming from one distribution throughout.

## References

<a id="ref-ABDKM...2013a"></a>Alfieri, L., Burek, P., Dutra, E., Krzeminski, B., Muraro, D., Thielen, J. and Pappenberger, F. (2013). GloFAS – Global Ensemble Streamflow Forecasting and Flood Early Warning. *Hydrology and Earth System Sciences*, 17(3), 1161–1175. [doi:10.5194/hess-17-1161-2013](https://doi.org/10.5194/hess-17-1161-2013)

<a id="ref-Gri1963a"></a>Gringorten, I. I. (1963). A Plotting Rule for Extreme Probability Paper. *Journal of Geophysical Research*, 68(3), 813–814. [doi:10.1029/jz068i003p00813](https://doi.org/10.1029/jz068i003p00813)

<a id="ref-HZAPS...2020a"></a>Harrigan, S., Zsoter, E., Alfieri, L., Prudhomme, C., Salamon, P., Wetterhall, F., Barnard, C., Cloke, H. and Pappenberger, F. (2020). GloFAS-ERA5 Operational Global River Discharge Reanalysis 1979–Present. *Earth System Science Data*, 12(3), 2043–2060. [doi:10.5194/essd-12-2043-2020](https://doi.org/10.5194/essd-12-2043-2020)

<a id="ref-Hos1990a"></a>Hosking, J. R. M. (1990). L-Moments: Analysis and Estimation of Distributions Using Linear Combinations of Order Statistics. *Journal of the Royal Statistical Society: Series B (Methodological)*, 52(1), 105–124. [doi:10.1111/j.2517-6161.1990.tb01775.x](https://doi.org/10.1111/j.2517-6161.1990.tb01775.x)

<a id="ref-HWW1985a"></a>Hosking, J. R. M., Wallis, J. R. and Wood, E. F. (1985). Estimation of the Generalized Extreme-Value Distribution by the Method of Probability-Weighted Moments. *Technometrics*, 27(3), 251–261. [doi:10.1080/00401706.1985.10488049](https://doi.org/10.1080/00401706.1985.10488049)

<a id="ref-Man1945a"></a>Mann, H. B. (1945). Nonparametric Tests Against Trend. *Econometrica*, 13(3), 245–259. [doi:10.2307/1907187](https://doi.org/10.2307/1907187)

<a id="ref-Ope2026c"></a>Open-Meteo (2026). Flood API. [open-meteo.com/en/docs/flood-api](https://open-meteo.com/en/docs/flood-api)

<a id="ref-Sen1968a"></a>Sen, P. K. (1968). Estimates of the Regression Coefficient Based on Kendall's Tau. *Journal of the American Statistical Association*, 63(324), 1379–1389. [doi:10.1080/01621459.1968.10480934](https://doi.org/10.1080/01621459.1968.10480934)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Extreme Temperature](extreme-temperature.md) · [Landslides](landslides.md)
