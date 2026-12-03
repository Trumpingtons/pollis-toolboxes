# Smart Buildings and Energy Grids — Overview

## Smart Buildings and Energy Grids in the Software of Smart Cities

Meters that read the energy of a building every hour or quarter of an hour, networks that bring heat to many buildings from central plants, batteries and solar panels beside a building, and the grid that balances a country's consumption and production are among the domains of smart-city software. Smart Buildings and Energy Grids takes one open data set for each: the hourly meters of the Building Data Genome 2 for buildings and heat networks ([Miller et al. (2020)](#ref-MKPAP...2020a)), the hourly output of a photovoltaic system from PVGIS ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)), and the real-time data of the French grid from RTE's éCO2mix ([RTE Réseau de transport d'électricité (2026)](#ref-RTE2026a)), and computes on each a measure from the literature of building energy and power systems.

## The Building Data Genome 2

The Building Data Genome 2, BDG2, is an open data set of 3,053 energy meters of 1,636 non-residential buildings at 19 sites in North America and Europe, read every hour through 2016 and 2017: whole-building electricity, heating and cooling water, steam and solar, with water and irrigation meters, the floor area, use and time zone of each building, and the weather of each site ([Miller et al. (2020)](#ref-MKPAP...2020a)). Part of it served the Great Energy Predictor III competition of ASHRAE, on the long-term prediction of building energy for measurement and verification. The buildings and sites have code names, such as Robin_office_Antonina, an office of the site Robin.

## Smart Metering: The Load Shape of a Building

Interval meters show not only how much energy a building uses, but when. Price proposed a set of parameters that describe the shape of a building's daily load: its near-base and near-peak loads, the hours of high load, and the times the load takes to rise to them and fall from them ([Price (2010)](#ref-Pri2010a)); Mathieu, Price, Kiliccote and Piette applied such methods to help building managers compare their buildings and find opportunities for demand response and efficiency ([Mathieu et al. (2011)](#ref-MPKP2011a)). Smart Metering computes them for a building, with its energy a year and square metre beside the buildings of its site. The method is in [Load Shape](load-shape.md).

## Energy Baseline: Savings Measured Against a Model

The savings of an energy-efficiency measure are the energy a building would have used without it less the energy it used: the first comes from a baseline model fitted to the readings before the measure. Granderson and colleagues compared ten such models on 537 buildings, and found the median CV(RMSE) below 25% for every model with twelve months of training data ([Granderson et al. (2016)](#ref-GTCSJ...2016a)). Energy Baseline fits the time-of-week-and-temperature model of Price and of Mathieu and colleagues to one year of a building's readings and predicts the other. The method is in [Energy Baseline](energy-baseline.md).

## District Heating: The Heat Load of a Network

A district heating system delivers heat to many buildings through a network of pipes; Werner reviewed its place in the world, and found a low use of district heating in buildings overall, with a higher commitment in Europe ([Werner (2017)](#ref-Wer2017a)). The heat load of a network varies with the seasons, mainly with the outdoor temperature, and through the day, mainly with the behaviour of its customers ([Gadd and Werner (2013)](#ref-GW2013a)). District Heating sums the steam or hot-water meters of the buildings of a BDG2 site into the load of a network, and measures its variations and the share a base plant would cover. The method is in [District Heating](district-heating.md).

## Microgrid: A Battery Beside a Building and Its Solar Panels

Lasseter and Paigi described a microgrid as a subsystem of generation and loads that can separate from the distribution system during disturbances ([Lasseter and Paigi (2004)](#ref-LP2004a)). Microgrid takes a building, a photovoltaic system on its site, and a battery, and schedules the battery by the rule of self-consumption or to make the largest power drawn from the grid as small as it can be, the aim of peak shaving that Oudalov, Cherkaoui and Beguin set for a battery reducing a customer's demand payment ([Oudalov, Cherkaoui and Beguin (2007)](#ref-OCB2007a)). The method is in [Microgrid](microgrid.md).

## Grid Mix: The Electricity of a Country

RTE, the operator of the French transmission grid, publishes every quarter of an hour the consumption of France, its forecasts, the production of each source, the exchanges at the borders and an estimate of the carbon emissions of the electricity produced ([RTE Réseau de transport d'électricité (2026)](#ref-RTE2026a)). Grid Mix reads the last days of them and summarises the mix, the carbon intensity and the forecast errors. The method is in [Grid Mix](grid-mix.md).

## References

<a id="ref-ECJRC2026a"></a>European Commission, Joint Research Centre (2026). PVGIS: Photovoltaic Geographical Information System, API Non-Interactive Service. [joint-research-centre.ec.europa.eu](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en)

<a id="ref-GW2013a"></a>Gadd, H. and Werner, S. (2013). Daily heat load variations in Swedish district heating systems. *Applied Energy*, 106, 47–55. [doi:10.1016/j.apenergy.2013.01.030](https://doi.org/10.1016/j.apenergy.2013.01.030)

<a id="ref-GTCSJ...2016a"></a>Granderson, J., Touzani, S., Custodio, C., Sohn, M. D., Jump, D. and Fernandes, S. (2016). Accuracy of automated measurement and verification (M&V) techniques for energy savings in commercial buildings. *Applied Energy*, 173, 296–308. [doi:10.1016/j.apenergy.2016.04.049](https://doi.org/10.1016/j.apenergy.2016.04.049)

<a id="ref-LP2004a"></a>Lasseter, R. H. and Paigi, P. (2004). Microgrid: a conceptual solution. *2004 IEEE 35th Annual Power Electronics Specialists Conference*, 4285–4290. [doi:10.1109/PESC.2004.1354758](https://doi.org/10.1109/PESC.2004.1354758)

<a id="ref-MPKP2011a"></a>Mathieu, J. L., Price, P. N., Kiliccote, S. and Piette, M. A. (2011). Quantifying Changes in Building Electricity Use, With Application to Demand Response. *IEEE Transactions on Smart Grid*, 2(3), 507–518. [doi:10.1109/TSG.2011.2145010](https://doi.org/10.1109/TSG.2011.2145010)

<a id="ref-MKPAP...2020a"></a>Miller, C., Kathirgamanathan, A., Picchetti, B., Arjunan, P., Park, J. Y., Nagy, Z., Raftery, P., Hobson, B. W., Shi, Z. and Meggers, F. (2020). The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition. *Scientific Data*, 7, 368. [doi:10.1038/s41597-020-00712-x](https://doi.org/10.1038/s41597-020-00712-x)

<a id="ref-OCB2007a"></a>Oudalov, A., Cherkaoui, R. and Beguin, A. (2007). Sizing and Optimal Operation of Battery Energy Storage System for Peak Shaving Application. *2007 IEEE Lausanne Power Tech*, 621–625. [doi:10.1109/PCT.2007.4538388](https://doi.org/10.1109/PCT.2007.4538388)

<a id="ref-Pri2010a"></a>Price, P. (2010). *Methods for Analyzing Electric Load Shape and its Variability*. Berkeley, CA: Lawrence Berkeley National Laboratory. [doi:10.2172/985909](https://doi.org/10.2172/985909)

<a id="ref-RTE2026a"></a>RTE Réseau de transport d'électricité (2026). Données éCO2mix nationales temps réel. [odre.opendatasoft.com/explore/dataset/eco2mix-national-tr](https://odre.opendatasoft.com/explore/dataset/eco2mix-national-tr/)

<a id="ref-Wer2017a"></a>Werner, S. (2017). International review of district heating and cooling. *Energy*, 137, 617–631. [doi:10.1016/j.energy.2017.04.045](https://doi.org/10.1016/j.energy.2017.04.045)

## See Also
- [Factsheet](factsheet.md) · [Load Shape](load-shape.md) · [Energy Baseline](energy-baseline.md) · [District Heating](district-heating.md) · [Microgrid](microgrid.md) · [Grid Mix](grid-mix.md) · [Decision Guide](decision-guide.md)
