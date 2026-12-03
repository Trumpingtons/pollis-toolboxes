# District Heating

## District Heating in the World

District heating delivers heat to many buildings through a network of pipes, from plants that serve them all. Werner reviewed district heating and cooling in the world across their market, technical, supply, environmental, institutional and future contexts, and found a low use of district heating in buildings overall, implementation rates that vary between countries, and a low recognition of its possible reductions of carbon dioxide emissions; Europe shows a higher commitment to the idea of district heating, lower specific emissions and a higher awareness of its benefits, and district cooling delivers much less than district heating ([Werner (2017)](#ref-Wer2017a)).

## Daily and Seasonal Variations of the Heat Load

Gadd and Werner found the heat load of district heating systems to vary both over the seasons, mainly with the outdoor temperature, and over the day, mainly with the social behaviour of the customers; the variations raise costs, through the capacity needed for the peak load and expensive peak fuels ([Gadd and Werner (2013)](#ref-GW2013a)). Applying their method to the hourly heat loads of 20 Swedish systems over calendar years, they found the hourly heat load additions beyond the daily averages to be between 3% and 6% of the annual volume of heat supplied to the network, and the daily heat load additions beyond the annual average heat load between 17% and 28%; and they estimated the short-term heat storage that would remove the daily variations at about 17% of the average daily heat supplied.

## How District Heating Builds the Load of a Network

District Heating takes as a network the buildings of a site of the Building Data Genome 2 with a steam or hot-water meter, the heat delivered to them in kWh each hour ([Miller et al. (2020)](#ref-MKPAP...2020a)). The heat load of the network is the sum of the meters in each hour; it only means the same from hour to hour if the same meters are counted, so the tab keeps the meters read in 97% of the hours or more, and the hours in which all of them report. Each meter misses a few hours, at different times; Fill Gaps fills each gap of a meter of up to that many hours by a straight line between the readings around it, so that more hours and days have every meter. Meters Counted lists the meters, the hours read and filled, and each one's share of the heat.

## How District Heating Measures the Variations

The function `heat_variations` of SmartRegions.jl follows the two measures of Gadd and Werner's abstract, over the days with all 24 hours: the daily variation, the heat delivered above the average load of each day, hour by hour, and the seasonal variation, the heat delivered above the average load of the whole period, day by day, each as a share of the heat of the period ([Gadd and Werner (2013)](#ref-GW2013a)). Each Year gives them for 2016 and 2017 apart. A campus whose buildings are heated by steam is not a Swedish city network, and its variations need not fall within the ranges Gadd and Werner found.

## The Load Duration Curve and the Base Plant

The heat load duration curve sorts the hourly loads of a period from the largest to the smallest: how many hours the load is above each level. Heat Load Duration Curve draws it, with the capacity of a base plant of the Base Plant percentage of the peak load. A plant of that capacity, running whenever the load needs it, delivers each hour the load or its capacity, whichever is less; District Heating gives the share of the heat it would deliver and its hours at full load a year, and Base Plant Sizes does so for plants of 10% to 100% of the peak. The rest of the heat, in the hours of highest load, would come from peak plants.

## Heat Load Against Temperature

Heat Load Against Temperature plots the mean heat load of each day against its mean outdoor temperature, from the weather of the site. The seasonal variation that Gadd and Werner attribute mainly to the outdoor temperature shows as a load that rises as the temperature falls ([Gadd and Werner (2013)](#ref-GW2013a)); the load that remains on the warmest days is the heat for hot water and processes, and the losses of the network where its meters measure them.

## References

<a id="ref-GW2013a"></a>Gadd, H. and Werner, S. (2013). Daily heat load variations in Swedish district heating systems. *Applied Energy*, 106, 47–55. [doi:10.1016/j.apenergy.2013.01.030](https://doi.org/10.1016/j.apenergy.2013.01.030)

<a id="ref-MKPAP...2020a"></a>Miller, C., Kathirgamanathan, A., Picchetti, B., Arjunan, P., Park, J. Y., Nagy, Z., Raftery, P., Hobson, B. W., Shi, Z. and Meggers, F. (2020). The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition. *Scientific Data*, 7, 368. [doi:10.1038/s41597-020-00712-x](https://doi.org/10.1038/s41597-020-00712-x)

<a id="ref-Wer2017a"></a>Werner, S. (2017). International review of district heating and cooling. *Energy*, 137, 617–631. [doi:10.1016/j.energy.2017.04.045](https://doi.org/10.1016/j.energy.2017.04.045)

## See Also
- [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Overview](overview.md) · [Factsheet](factsheet.md)
