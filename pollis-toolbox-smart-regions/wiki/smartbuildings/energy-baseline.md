# Energy Baseline

## Baselines for Measurement and Verification

The savings of a measure taken in a building, such as new controls or lighting, cannot be read from its meter, because the building after the measure is not the building before it under the same weather and use. Measurement and verification estimates them from a baseline model: fitted to the readings of a baseline period, it predicts the energy the building would have used in the reporting period, and the avoided energy is that prediction less the energy measured. Granderson and colleagues tested ten baseline models, from simple to advanced, on the interval data of 537 buildings, and found that the median CV(RMSE) of every model was below 25% with twelve months of training data ([Granderson et al. (2016)](#ref-GTCSJ...2016a)).

## The Time-of-Week-and-Temperature Model

Price wrote the load of a building at a time as a coefficient for its time of the week plus a piecewise-linear effect of the outdoor temperature: the temperature is split into bins between given boundaries, with a variable for each bin, and a separate coefficient for each bin, so that the load can depend on temperature with a different slope in each range ([Price (2010)](#ref-Pri2010a), Equations 7 and 8). Mathieu, Price, Kiliccote and Piette used a regression with a time-of-week indicator and a piecewise linear and continuous dependence on the outdoor temperature to quantify changes in a building's electricity use, such as those of demand response ([Mathieu et al. (2011)](#ref-MPKP2011a)). In the form Granderson and colleagues tested, the temperature effect is estimated apart for the hours of high and low load, the occupied and unoccupied modes of the building ([Granderson et al. (2016)](#ref-GTCSJ...2016a)).

## How Energy Baseline Fits the Model

Energy Baseline fits the model of Price's Equation 8 by least squares to the hourly electricity of a building of the Building Data Genome 2 in the Baseline Year, with the hourly temperature of its site from the weather of the data set ([Miller et al. (2020)](#ref-MKPAP...2020a)): a coefficient for each of the 168 hours of the week, Monday 0:00 to Sunday 23:00, and a slope for each bin of temperature, the bins between the Temperature Bins in °C, the lowest open below and the highest open above. The function `towt_fit` of SmartRegions.jl fits it, with one set of temperature slopes for all hours, and `towt_predict` predicts the load at any hour from its time and temperature. Hours without a temperature give no prediction. Temperature Slopes gives the slopes, in kW a degree.

## NMBE and CV(RMSE)

Granderson and colleagues consulted about twenty practitioners of evaluation, implementation and utility programmes, who found two metrics the most meaningful for measurement and verification ([Granderson et al. (2016)](#ref-GTCSJ...2016a)). The normalised mean bias error, NMBE, is the mean of the errors divided by the mean of the energy measured, in percent: positive when the model predicts less energy in total than was measured, negative when it predicts more, and the same at any timescale. The coefficient of variation of the root mean squared error, CV(RMSE), is the root mean squared error divided by the mean of the energy measured: the typical error of a reading at the timescale of the data, hourly here. The function `baseline_metrics` computes both, and Energy Baseline gives them for the baseline year, where the model was fitted, and for the reporting period, the other year.

## Avoided Energy in the Reporting Period

Avoided Energy gives the energy the baseline predicts for the reporting period less the energy measured, in MWh and as a share of the prediction. A model with a coefficient for each hour of the week has an NMBE of zero in its own year, since least squares makes the mean of its errors zero there; in the reporting period, a negative NMBE means the building used less than its baseline. Each Month gives the difference month by month, and Residuals by Hour of the Week the hours of the week where it lies, which show whether the change concerns the working hours, the nights or the weekends.

## What Energy Baseline Does Not Know

The two years of BDG2 hold no record of what changed in a building between them, so the avoided energy of Energy Baseline is the difference between the years once the hours of the week and the temperature are allowed for, whatever its cause: a measure, a change of use or occupancy, or a change of the meter. A large difference across all the buildings of a site at once points to the data rather than the buildings; [Diagnostics](diagnostics.md) shows how to see it.

## References

<a id="ref-GTCSJ...2016a"></a>Granderson, J., Touzani, S., Custodio, C., Sohn, M. D., Jump, D. and Fernandes, S. (2016). Accuracy of automated measurement and verification (M&V) techniques for energy savings in commercial buildings. *Applied Energy*, 173, 296–308. [doi:10.1016/j.apenergy.2016.04.049](https://doi.org/10.1016/j.apenergy.2016.04.049)

<a id="ref-MPKP2011a"></a>Mathieu, J. L., Price, P. N., Kiliccote, S. and Piette, M. A. (2011). Quantifying Changes in Building Electricity Use, With Application to Demand Response. *IEEE Transactions on Smart Grid*, 2(3), 507–518. [doi:10.1109/TSG.2011.2145010](https://doi.org/10.1109/TSG.2011.2145010)

<a id="ref-MKPAP...2020a"></a>Miller, C., Kathirgamanathan, A., Picchetti, B., Arjunan, P., Park, J. Y., Nagy, Z., Raftery, P., Hobson, B. W., Shi, Z. and Meggers, F. (2020). The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition. *Scientific Data*, 7, 368. [doi:10.1038/s41597-020-00712-x](https://doi.org/10.1038/s41597-020-00712-x)

<a id="ref-Pri2010a"></a>Price, P. (2010). *Methods for Analyzing Electric Load Shape and its Variability*. Berkeley, CA: Lawrence Berkeley National Laboratory. [doi:10.2172/985909](https://doi.org/10.2172/985909)

## See Also
- [Load Shape](load-shape.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Factsheet](factsheet.md)
