# Grid Mix

## RTE's éCO2mix

RTE, the operator of the French electricity transmission grid, publishes in its éCO2mix application, every quarter of an hour, the electricity consumption of France and its forecasts made the day before and on the day, the production by source of the energy mix, the consumption of pumped-storage stations, the physical exchanges at the borders and an estimate of the carbon emissions of electricity production in France ([RTE Réseau de transport d'électricité (2026)](#ref-RTE2026a)). The real-time data are published on ODRE, Open Data Réseaux Énergies, under the Licence Ouverte; they come from the telemetry of the installations, completed by estimates, and are replaced by consolidated and then definitive data in the following months.

## How Grid Mix Reads éCO2mix

The function `eco2mix` of SmartRegions.jl downloads the real-time data of the last Days, once a day, and keeps them in the table `grid`: the time in the local time of Paris; the consumption and its forecasts of the day before and of the day; the production of nuclear, gas, coal, oil, wind, solar, hydro and bioenergy; the pumping, negative while pumping; and the physical exchanges, negative when France exports, all in MW; and the carbon intensity, in grams of CO₂ a kWh. The quarters of an hour not yet published are left out. Times Published gives the quarters of an hour of each day, of 96, and the last time published.

## The Production Mix

Grid Mix gives the share of each source in the production of the period, from the sum of its production over the quarters of an hour; Production by Source draws the production of each source through the period. The pumping and the exchanges are not production: the consumption of France equals the production less the pumping and less the net exports, apart from the losses and the errors of the estimates.

## The Carbon Intensity of the Electricity Produced

The carbon intensity of éCO2mix is RTE's estimate of the carbon emissions of the electricity produced in France, per kilowatt-hour produced ([RTE Réseau de transport d'électricité (2026)](#ref-RTE2026a)). The electricity imported is not in it, so it is not the intensity of the electricity consumed in France at the hours France imports. Carbon Intensity and Consumption draws it beside the consumption; Cleanest Hours of the Day gives its mean at each hour of the day, the cleanest first, the hours at which a load that can wait, such as a battery or a heat pump with storage, would cause the least emissions in production.

## Forecasts of the Consumption

RTE publishes its forecast of the consumption made the day before and its forecast made on the day. Forecasts Against Consumption gives the mean absolute error of each over the period, in MW and as a share of the consumption, and the quarters of an hour of the largest errors of the forecast of the day before. The real-time consumption is itself an estimate, replaced later by consolidated data.

## References

<a id="ref-RTE2026a"></a>RTE Réseau de transport d'électricité (2026). Données éCO2mix nationales temps réel. [odre.opendatasoft.com/explore/dataset/eco2mix-national-tr](https://odre.opendatasoft.com/explore/dataset/eco2mix-national-tr/)

## See Also
- [Microgrid](microgrid.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Overview](overview.md)
