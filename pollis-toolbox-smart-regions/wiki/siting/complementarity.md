# Complementarity

## Hybrid Power Stations

The weather and climate driven sources of energy vary in space and in time, and a hybrid of two or more of them in a single power station, such as wind and solar, is one of the commonly mentioned solutions to the mismatch between demand and the supply of renewable generation; its operation rests on the complementary nature of the sources ([Jurasz et al. (2020)](#ref-JCKGB2020a)). The tab Solar and Wind Together of the panel Renewable Energy Siting looks at the two in the same place.

## Temporal Complementarity

Jurasz et al. review the studies of the temporal, spatial and spatiotemporal complementarity of renewable sources, the concepts and the metrics they use ([Jurasz et al. (2020)](#ref-JCKGB2020a)). The tab Solar and Wind Together of Renewable Energy Siting looks at the temporal complementarity of solar and wind in one place: their hourly output from PVGIS ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)) and from ERA5's wind through a turbine's power curve ([Hersbach et al. (2020)](#ref-HBBHH...2020a); [Duffy (2020)](#ref-Duf2020a)).

## The Same Hours

The tab Solar and Wind Together of Renewable Energy Siting joins the hours of PVGIS, the output of 1 kWp fixed at the best slope with 14% of losses, to the hours of ERA5 at the same point, both in UTC, and turns each into a capacity factor: the output of 1 kWp in kW for solar, the turbine's output over its rated power for wind, the speed at 100 m raised to the hub by a power law as in the tab Wind Resource.

## Correlation Over Hours, Days and Months

The tab Solar and Wind Together of Renewable Energy Siting gives the Pearson correlation of the capacity factors of solar and wind over the hours, over the means of the days and over the means of the months: a negative correlation means that when one produces more than its mean the other tends to produce less. The three can differ; the Next Step Correlation Month by Month gives the correlation within each month.

## A Mix of Both

The Share of Solar of the tab Solar and Wind Together in Renewable Energy Siting splits the capacity of a mix between solar and wind, and the tab gives the mean capacity factor of each and of the mix, its standard deviation over the hours, and the share of the hours and of the days under 10% of the capacity. The Next Step Every Share of Solar gives them for every share from 0 to 100%.

## References

<a id="ref-Duf2020a"></a>Duffy, P. (2020). turbine-models: NLR Wind Turbine Power Curve Archive. [doi:10.11578/dc.20210112.1](https://doi.org/10.11578/dc.20210112.1)

<a id="ref-ECJRC2026a"></a>European Commission, Joint Research Centre (2026). PVGIS: Photovoltaic Geographical Information System, API Non-Interactive Service. [joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-JCKGB2020a"></a>Jurasz, J., Canales, F. A., Kies, A., Guezgouz, M. and Beluco, A. (2020). A Review on the Complementarity of Renewable Energy Sources: Concept, Metrics, Application and Future Research Directions. *Solar Energy*, 195, 703–724. [doi:10.1016/j.solener.2019.11.087](https://doi.org/10.1016/j.solener.2019.11.087)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Solar Yield](solar-yield.md) · [Wind Resource](wind-resource.md)
