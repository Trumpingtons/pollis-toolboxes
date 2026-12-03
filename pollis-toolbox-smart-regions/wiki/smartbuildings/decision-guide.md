# Smart Buildings and Energy Grids — Decision Guide

## Which Tab of Smart Buildings and Energy Grids to Use

| Question | Tab | Data |
|---|---|---|
| How much energy does a building use against its neighbours, and when does its load rise and fall? | Smart Metering | The hourly electricity of a building of the Building Data Genome 2 ([Miller et al. (2020)](#ref-MKPAP...2020a)) |
| How much energy did a building save after a change? | Energy Baseline | A year of readings and temperatures before the change and a year after |
| How does the heat load of a network vary, and how large a base plant would it need? | District Heating | The steam or hot-water meters of the buildings of a site |
| How much would a battery lower the peak drawn from the grid, beside solar panels? | Microgrid | A building's load and the output of PVGIS at its site ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)) |
| What produces the electricity of France now, and at which hours is it cleanest? | Grid Mix | RTE's éCO2mix ([RTE Réseau de transport d'électricité (2026)](#ref-RTE2026a)) |

## Choosing a Building of the Building Data Genome 2

A building to study needs readings in most hours of both years: Readings Check shows its gaps, zeros and flat runs. A building whose site changes as a whole from one year to the next, as Lamb's electricity does from 2016 to 2017, serves Smart Metering but not Energy Baseline. Microgrid needs the position of the site, which BDG2 gives for most sites; Buildings of the Site shows which. Comparing a building's energy a square metre with others is fairest among buildings of the same use, which Buildings of the Same Use does.

## Choosing the Baseline Year and the Temperature Bins

The baseline year is the year before the change whose savings are measured; in BDG2, with no record of changes, either year can be the baseline and the other the reporting period. Granderson and colleagues found the median CV(RMSE) of every model they tested below 25% with twelve months of training data ([Granderson et al. (2016)](#ref-GTCSJ...2016a)). Temperature Bins set where the slope of the load against the temperature may change, as the boundaries of the bins of Price's model ([Price (2010)](#ref-Pri2010a)). Bins with few hours give uncertain slopes: Temperature Slopes shows them.

## Choosing the Heat Meters and the Gaps to Fill

District Heating sums the steam or the hot-water meters of a site. A site with many meters and a plausible heat use a square metre makes the most network-like load; meters in other units than kWh make the sum meaningless, and Meters Counted shows each meter's share. Fill Gaps trades the length of the gaps filled by a straight line against the number of whole days: 0 fills none, and a few hours fills the short gaps of each meter that would otherwise leave out the whole day. Base Plant sets the size of the base plant whose heat District Heating gives; Base Plant Sizes gives every size from 10% to 100% of the peak.

## Choosing the Solar System and the Battery

Peak Power sets the size of the photovoltaic system in kWp, and Slope and Azimuth its orientation, azimuth 0 facing south; Solar Output Check gives the yield of each choice over the year. Battery and Battery Power set the energy and the power of the battery. Oudalov, Cherkaoui and Beguin sized a battery for peak shaving as the one of least capacity that brings the customer the greatest benefit from a lower demand payment ([Oudalov, Cherkaoui and Beguin (2007)](#ref-OCB2007a)); Battery Sizes shows how the peak falls with smaller and larger batteries. The month matters: Each Month of the Year shows the months of the highest peaks, where a demand payment is set.

## Self-Consumption or Peak Shaving

The rule of self-consumption raises the share of the solar output used on site ([Luthander et al. (2015)](#ref-LWNP2015a)); peak shaving lowers the largest power drawn from the grid. A building that pays for its peak power gains more from peak shaving, and one that sells its surplus output for less than it buys electricity gains more from self-consumption. The peak-shaving schedule of Microgrid knows every hour of the month in advance, so it gives the lowest peak the battery could reach, not what a battery run on forecasts would reach.

## Choosing the Days of éCO2mix

Days sets how many of the last days Grid Mix reads. A few days show the hours of a week; more days show the change of the mix with the weather, such as the wind and solar output. The last day is incomplete until RTE publishes it.

## References

<a id="ref-ECJRC2026a"></a>European Commission, Joint Research Centre (2026). PVGIS: Photovoltaic Geographical Information System, API Non-Interactive Service. [joint-research-centre.ec.europa.eu](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en)

<a id="ref-GTCSJ...2016a"></a>Granderson, J., Touzani, S., Custodio, C., Sohn, M. D., Jump, D. and Fernandes, S. (2016). Accuracy of automated measurement and verification (M&V) techniques for energy savings in commercial buildings. *Applied Energy*, 173, 296–308. [doi:10.1016/j.apenergy.2016.04.049](https://doi.org/10.1016/j.apenergy.2016.04.049)

<a id="ref-LWNP2015a"></a>Luthander, R., Widén, J., Nilsson, D. and Palm, J. (2015). Photovoltaic self-consumption in buildings: A review. *Applied Energy*, 142, 80–94. [doi:10.1016/j.apenergy.2014.12.028](https://doi.org/10.1016/j.apenergy.2014.12.028)

<a id="ref-MKPAP...2020a"></a>Miller, C., Kathirgamanathan, A., Picchetti, B., Arjunan, P., Park, J. Y., Nagy, Z., Raftery, P., Hobson, B. W., Shi, Z. and Meggers, F. (2020). The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition. *Scientific Data*, 7, 368. [doi:10.1038/s41597-020-00712-x](https://doi.org/10.1038/s41597-020-00712-x)

<a id="ref-OCB2007a"></a>Oudalov, A., Cherkaoui, R. and Beguin, A. (2007). Sizing and Optimal Operation of Battery Energy Storage System for Peak Shaving Application. *2007 IEEE Lausanne Power Tech*, 621–625. [doi:10.1109/PCT.2007.4538388](https://doi.org/10.1109/PCT.2007.4538388)

<a id="ref-Pri2010a"></a>Price, P. (2010). *Methods for Analyzing Electric Load Shape and its Variability*. Berkeley, CA: Lawrence Berkeley National Laboratory. [doi:10.2172/985909](https://doi.org/10.2172/985909)

<a id="ref-RTE2026a"></a>RTE Réseau de transport d'électricité (2026). Données éCO2mix nationales temps réel. [odre.opendatasoft.com/explore/dataset/eco2mix-national-tr](https://odre.opendatasoft.com/explore/dataset/eco2mix-national-tr/)

## See Also
- [Diagnostics](diagnostics.md) · [Overview](overview.md) · [Factsheet](factsheet.md) · [Load Shape](load-shape.md) · [Microgrid](microgrid.md)
