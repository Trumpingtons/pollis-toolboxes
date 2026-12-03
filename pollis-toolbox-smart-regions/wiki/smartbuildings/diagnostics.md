# Smart Buildings and Energy Grids — Diagnostics

## Gaps, Zeros and Flat Runs in Meter Readings

The meters of the Building Data Genome 2 miss hours, and some report zero or the same value for long runs, when a meter or its logger fails ([Miller et al. (2020)](#ref-MKPAP...2020a)). Readings Check gives, for the building of Smart Metering, Energy Baseline or Microgrid, the hours of 2016 and 2017 without a reading, of 17,544, the readings of zero, the longest run of the same reading in hours, and the months with fewer than 90% of their hours. A run of the same reading over days is more likely a failure than a load. Buildings of the Site lists the other buildings of the site with their meters, for another choice.

## A Change Across a Whole Site

A change of the data can look like a change of the buildings. At the site Lamb, the electricity of every building falls to about 60% from 2016 to 2017, which no measure taken in one building explains; a baseline fitted to 2016 there predicts 2017 badly, and its avoided energy is a change of the data. Comparing the energy of each year across the buildings of a site, with Buildings of the Site and Each Year, shows such a change before a building's savings are read. Miller and colleagues noted that the meters of BDG2 were cleaned of some errors, and that some were in other units than kWh ([Miller et al. (2020)](#ref-MKPAP...2020a)); among the hot-water meters of the sites Eagle and Fox, values far beyond any plausible heat use show such units.

## Checking the Baseline Model

A baseline with an NMBE and CV(RMSE) well within the ranges Granderson and colleagues found for twelve months of training data fits its year well; a CV(RMSE) far above them means the hours of the week and the temperature explain the load poorly, and its avoided energy is uncertain ([Granderson et al. (2016)](#ref-GTCSJ...2016a)). Residuals by Hour of the Week gives the hours of the week where the reporting period departs most from the baseline: residuals at all hours alike point to a change of the whole load, those of some hours to a change of schedule. Measured and Baseline by Day shows the days the departure begins.

## Checking the Heat Network

The heat load of District Heating is the sum of the meters counted, and Meters Counted gives each meter's hours read and filled and its share of the heat. A meter with a large share and many filled hours weighs heavily on the shape of the load. Filling gaps by a straight line is a choice of the panel: a gap of up to Fill Gaps hours is filled, and a Fill Gaps of 0 leaves every gap unfilled, with fewer whole days. The hourly additions that Gadd and Werner measured come from hourly loads, so filled hours, which are straight lines, lower the daily variation a little ([Gadd and Werner (2013)](#ref-GW2013a)).

## Checking the Solar Output and the Battery

Solar Output Check gives the yield of the system in kWh a kWp over the year: a yield far from that of systems at the same latitude points to a wrong position, slope or azimuth. The position of a site in BDG2 is that of its weather station or city, not of each building. A month in which the peak drawn from the grid is the same with and without the battery, or a battery that never empties, shows a battery too small or too large for the load; Battery Sizes and Each Month of the Year show it.

## Checking éCO2mix

Times Published gives the quarters of an hour of each day, of 96, and those without a carbon intensity. The days at the end of the period are incomplete until RTE publishes them, and the real-time values are later replaced by consolidated ones ([RTE Réseau de transport d'électricité (2026)](#ref-RTE2026a)).

## References

<a id="ref-GW2013a"></a>Gadd, H. and Werner, S. (2013). Daily heat load variations in Swedish district heating systems. *Applied Energy*, 106, 47–55. [doi:10.1016/j.apenergy.2013.01.030](https://doi.org/10.1016/j.apenergy.2013.01.030)

<a id="ref-GTCSJ...2016a"></a>Granderson, J., Touzani, S., Custodio, C., Sohn, M. D., Jump, D. and Fernandes, S. (2016). Accuracy of automated measurement and verification (M&V) techniques for energy savings in commercial buildings. *Applied Energy*, 173, 296–308. [doi:10.1016/j.apenergy.2016.04.049](https://doi.org/10.1016/j.apenergy.2016.04.049)

<a id="ref-MKPAP...2020a"></a>Miller, C., Kathirgamanathan, A., Picchetti, B., Arjunan, P., Park, J. Y., Nagy, Z., Raftery, P., Hobson, B. W., Shi, Z. and Meggers, F. (2020). The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition. *Scientific Data*, 7, 368. [doi:10.1038/s41597-020-00712-x](https://doi.org/10.1038/s41597-020-00712-x)

<a id="ref-RTE2026a"></a>RTE Réseau de transport d'électricité (2026). Données éCO2mix nationales temps réel. [odre.opendatasoft.com/explore/dataset/eco2mix-national-tr](https://odre.opendatasoft.com/explore/dataset/eco2mix-national-tr/)

## See Also
- [Load Shape](load-shape.md) · [Energy Baseline](energy-baseline.md) · [District Heating](district-heating.md) · [Microgrid](microgrid.md) · [Grid Mix](grid-mix.md) · [Decision Guide](decision-guide.md)
