# Load Shape

## Interval Meters and the Shape of a Building's Load

A meter read every hour or quarter of an hour gives the load of a building through the day: low at night, rising in the morning, high through the working day and falling in the evening, in a typical office or shop. Mathieu, Price, Kiliccote and Piette presented methods for analysing such interval data of commercial and industrial buildings, so that their managers could understand their consumption over time, compare it with other buildings, and find opportunities for demand response, energy efficiency, the elimination of waste and the management of peak load ([Mathieu et al. (2011)](#ref-MPKP2011a)).

## Price's Parameters of the Daily Load

Price proposed a set of parameters that describe the load shape of a day in many buildings ([Price (2010)](#ref-Pri2010a)). As the very highest reading of a day may stand far above all the others, he took the near-peak load, the 97.5th percentile of the day's load, as more stable and often more relevant than the peak, and the near-base load, the 2.5th percentile. The high-load duration is the time the load is closer to the near-peak load than to the near-base load. The rise time runs from the latest time in the morning the load is close to the base, less than the near-base load plus 5% of the difference between near-peak and near-base, to the first time the load is more than halfway to the near-peak; the fall time runs from the end of the high-load period back to the base. Price noted that these definitions give useful numbers for loads shaped like those of offices and shops, but not for loads that hardly vary or that have many sharp peaks in a day.

## How Smart Metering Computes the Load Shape

Smart Metering reads the hourly electricity of a building of the Building Data Genome 2, in kWh an hour, which is the mean load of the hour in kW ([Miller et al. (2020)](#ref-MKPAP...2020a)). The function `load_shape` of SmartRegions.jl computes Price's parameters for each day with at least 20 readings; the times are counted in hours, so the high-load duration is the number of high-load hours, and the rise and fall times are missing on days when the load does not return close to its near-base. The tab gives the median of each parameter over the weekdays and over the weekends of 2016 and 2017.

## Energy a Year and Square Metre

Smart Metering also gives the energy of a year of each building of the site, from the mean of its hourly readings, and the same per square metre of floor area, from the area in the metadata of BDG2, and ranks the building among those of the same use at its site. Buildings of the Same Use sets it among all the buildings of its use in BDG2, with their quartiles. Electricity alone is only part of a building's energy where heat comes from gas, steam or hot water, which other meters read.

## Reading the Base Load Through the Year

Base Load Through the Year gives the median near-base and near-peak loads of the weekdays of each month, and the near-base as a share of the near-peak. A near-base load close to the near-peak means that much of the load runs day and night; Price showed the nighttime near-base and daytime near-peak loads of buildings day by day to make such loads visible ([Price (2010)](#ref-Pri2010a)). Load by Hour of the Week draws the mean load of each hour of the week in each year, the pattern that the time-of-week coefficients of [Energy Baseline](energy-baseline.md) capture.

## References

<a id="ref-MPKP2011a"></a>Mathieu, J. L., Price, P. N., Kiliccote, S. and Piette, M. A. (2011). Quantifying Changes in Building Electricity Use, With Application to Demand Response. *IEEE Transactions on Smart Grid*, 2(3), 507–518. [doi:10.1109/TSG.2011.2145010](https://doi.org/10.1109/TSG.2011.2145010)

<a id="ref-MKPAP...2020a"></a>Miller, C., Kathirgamanathan, A., Picchetti, B., Arjunan, P., Park, J. Y., Nagy, Z., Raftery, P., Hobson, B. W., Shi, Z. and Meggers, F. (2020). The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition. *Scientific Data*, 7, 368. [doi:10.1038/s41597-020-00712-x](https://doi.org/10.1038/s41597-020-00712-x)

<a id="ref-Pri2010a"></a>Price, P. (2010). *Methods for Analyzing Electric Load Shape and its Variability*. Berkeley, CA: Lawrence Berkeley National Laboratory. [doi:10.2172/985909](https://doi.org/10.2172/985909)

## See Also
- [Energy Baseline](energy-baseline.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Factsheet](factsheet.md)
