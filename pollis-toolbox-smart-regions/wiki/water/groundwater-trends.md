# Groundwater Trends

## France's Network of Groundwater Levels

Hub'Eau's API of piezometry gives the measurements of the level of the water in France's aquifers, from all the partners of the water information system, through ADES, the national portal of groundwater data, updated daily; levels are in metres above the French levelling datum (NGF) and depths in metres below the measuring mark ([Hub'Eau (2026b)](#ref-Hub2026b)). The functions `groundwater_wells` and `groundwater_levels` of SmartRegions.jl read the wells in a box and the levels of one well; the tab Groundwater Levels of Water Resources and Irrigation reads the wells within the Radius of the place and the daily mean level of the Well, or of the well within it measured in the last year with the most measurements.

## The Seasons of an Aquifer

The tab Groundwater Levels of Water Resources and Irrigation gives the mean level of each calendar month over every day measured, and the mean, lowest and highest level and the range of each of the last fifteen years. The last level measured is set against the mean of its month, to show whether the aquifer stands above or below its usual level for the season; the Next Step Level Through the Years draws every day measured.

## The Mann-Kendall Test

Mann proposed nonparametric tests against trend, for a series observed over time ([Mann (1945)](#ref-Man1945a)), with the statistic S of Kendall's rank correlation between the values and time: the number of pairs of a later and an earlier value in which the later is higher, less the number in which it is lower ([Kendall (1975)](#ref-Ken1975a)). Under no trend, S has mean zero and a variance known from the number of values, corrected for tied values, and its normal score gives a two-sided p-value. The function `mann_kendall` of SmartRegions.jl computes S, its variance with the correction for ties, the normal score Z with a continuity correction and the p-value; the tab Groundwater Levels of Water Resources and Irrigation applies it to the yearly mean level of the years measured on 300 days or more.

## Sen's Slope

Sen studied a simple and robust estimator of the slope of a regression, based on Kendall's rank correlation: the median of the slopes of the lines joining every pair of points with different times, which is less vulnerable to gross errors than the least squares estimator ([Sen (1968)](#ref-Sen1968a)). The function `sens_slope` of SmartRegions.jl computes it; the tab Groundwater Levels of Water Resources and Irrigation gives it in cm a year, for the yearly mean level.

## Trends Month by Month

Hirsch, Slack and Smith proposed the seasonal Kendall test, a nonparametric test for trend for monthly series with seasonality, missing values or skewness, and the seasonal Kendall slope estimator of the magnitude of the trend; they note that neither the seasonal Kendall test nor its parametric alternatives can be considered an exact test in the presence of serial correlation ([Hirsch, Slack and Smith (1982)](#ref-HSS1982a)). The Next Step Trend Month by Month of Groundwater Levels in Water Resources and Irrigation applies the Mann-Kendall test and Sen's slope to the mean level of each calendar month apart, over the years, to show whether the high and low waters of the year moved alike.

## Serial Correlation of Groundwater Levels

The yearly mean levels of a well may be serially correlated, and Hirsch, Slack and Smith note that neither their test nor its alternatives is exact when the values are ([Hirsch, Slack and Smith (1982)](#ref-HSS1982a)). The p-value that the tab Groundwater Levels of Water Resources and Irrigation gives treats the years as independent; the Next Step Level Through the Years shows whether high or low years come in runs.

## References

<a id="ref-HSS1982a"></a>Hirsch, R. M., Slack, J. R. and Smith, R. A. (1982). Techniques of Trend Analysis for Monthly Water Quality Data. *Water Resources Research*, 18(1), 107–121. [doi:10.1029/wr018i001p00107](https://doi.org/10.1029/wr018i001p00107)

<a id="ref-Hub2026b"></a>Hub'Eau (2026b). API Piézométrie. [hubeau.eaufrance.fr/page/api-piezometrie](https://hubeau.eaufrance.fr/page/api-piezometrie)

<a id="ref-Ken1975a"></a>Kendall, M. G. (1975). *Rank Correlation Methods*. London: Charles Griffin.

<a id="ref-Man1945a"></a>Mann, H. B. (1945). Nonparametric Tests Against Trend. *Econometrica*, 13(3), 245–259. [doi:10.2307/1907187](https://doi.org/10.2307/1907187)

<a id="ref-Sen1968a"></a>Sen, P. K. (1968). Estimates of the Regression Coefficient Based on Kendall's Tau. *Journal of the American Statistical Association*, 63(324), 1379–1389. [doi:10.1080/01621459.1968.10480934](https://doi.org/10.1080/01621459.1968.10480934)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Low Flows](low-flows.md) · [Drought Index](drought-index.md)
