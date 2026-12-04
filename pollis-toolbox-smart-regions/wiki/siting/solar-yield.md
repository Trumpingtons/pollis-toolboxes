# Solar Yield

## PVGIS's Hourly Output

PVGIS, the Photovoltaic Geographical Information System of the European Commission's Joint Research Centre, answers requests over the web without an account, among them the hourly radiation and the hourly output of a photovoltaic system of a given peak power, losses, mounting, slope and azimuth at a point, for the years of its radiation databases ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)). The function `pvgis_series` of SmartRegions.jl asks it for 1 kWp of crystalline silicon modules from From to To, and the tab Solar Yield of the panel Renewable Energy Siting sums the hours into the output of a year and of each month.

## Radiation From Satellites

Huld, Müller and Gambardella described a database of solar radiation derived from satellite data for estimating the performance of photovoltaic systems in Europe and Africa ([Huld, Müller and Gambardella (2012)](#ref-HMG2012a)). The tab Solar Yield of Renewable Energy Siting names the radiation database PVGIS used for the place, and its hourly data cover 2005 to 2023.

## System Losses

The output PVGIS gives is that of the modules less the losses of the system, in per cent of the output ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)). The System Losses of the tab Solar Yield in Renewable Energy Siting set them, 14% by default; the capacity factor the tab gives is the mean output of 1 kW over every hour of the years.

## The Best Slope and Azimuth

For a fixed mounting, PVGIS can find the slope and azimuth of the modules that give the most output over the year at the place ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)). The tab Solar Yield of Renewable Energy Siting asks for them, and gives the slope in degrees and the azimuth as PVGIS counts it, 0 facing south, 90 west and -90 east.

## Single-Axis and Two-Axis Trackers

PVGIS computes the output of modules turning about a horizontal axis from north to south and of modules following the sun about two axes ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)). The tab Solar Yield of Renewable Energy Siting gives the three from the same hours, and the Next Step Gain of Tracking by Month how much each tracker adds to the fixed mounting in each month.

## References

<a id="ref-ECJRC2026a"></a>European Commission, Joint Research Centre (2026). PVGIS: Photovoltaic Geographical Information System, API Non-Interactive Service. [joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en)

<a id="ref-HMG2012a"></a>Huld, T., Müller, R. and Gambardella, A. (2012). A new solar radiation database for estimating PV performance in Europe and Africa. *Solar Energy*, 86(6), 1803–1815. [doi:10.1016/j.solener.2012.03.006](https://doi.org/10.1016/j.solener.2012.03.006)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Complementarity](complementarity.md)
