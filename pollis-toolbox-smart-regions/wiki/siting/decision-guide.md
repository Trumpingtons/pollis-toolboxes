# Renewable Energy Siting — Decision Guide

## Which Tab of Renewable Energy Siting to Use

| Question | Tab | Data |
|---|---|---|
| How much does 1 kWp produce in a year and in each month, and how much does a tracker add? | Solar Yield | PVGIS ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)) |
| How strong and steady is the wind, where does it come from, and what would a turbine produce? | Wind Resource | ERA5 ([Hersbach et al. (2020)](#ref-HBBHH...2020a)) and NREL's turbine-models ([Duffy (2020)](#ref-Duf2020a)) |
| How much land is left for solar parks, and how many MW could it hold? | Suitable Land | The Copernicus DEM ([European Space Agency and Airbus (2022)](#ref-ESAA2022a)), ESA WorldCover ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)) and OpenStreetMap |
| How far is the land from a line or a substation of a given voltage? | Distance to the Grid | OpenStreetMap ([Haklay and Weber (2008)](#ref-HW2008a)) |
| What is already built, of which source and output, and how much land does it take per MW? | Existing Plants | OpenStreetMap |
| Do solar and wind fill each other's gaps, and how does a mix of both behave? | Solar and Wind Together | PVGIS and ERA5 ([Jurasz et al. (2020)](#ref-JCKGB2020a)) |

## Choosing the Place and Radius of Renewable Energy Siting

The Longitude and Latitude of the tabs Solar Yield, Wind Resource and Solar and Wind Together of Renewable Energy Siting set the point whose hours PVGIS and ERA5 give; those of Suitable Land, Distance to the Grid and Existing Plants set the centre of a square, and the Radius its half side, in km. Suitable Land reads cells of 30 m, a million for a Radius of 15 km, and Distance to the Grid cells of 100 m.

## Choosing the Years of Renewable Energy Siting

PVGIS's hourly data cover 2005 to 2023 ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)), and ERA5 from 1940 to a few days ago ([Open-Meteo (2026)](#ref-Ope2026b)). The From and To of the tabs Solar Yield, Wind Resource and Solar and Wind Together of Renewable Energy Siting set the years; the Next Steps Year by Year of Solar Yield and Output by Month of Wind Resource show how much one year differs from another.

## Choosing the System Losses of Solar Yield

The System Losses of the tab Solar Yield in Renewable Energy Siting are the losses of the whole system, in per cent of the output of the modules ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)), 14% by default; the output falls in proportion.

## Choosing the Turbine of Wind Resource

The Turbine of the tabs Wind Resource and Solar and Wind Together of Renewable Energy Siting chooses a power curve of NREL's turbine-models ([Duffy (2020)](#ref-Duf2020a)), each read at the height of its own hub: the IEA Wind 3.4 MW reference turbine, of a rotor of 130 m and a hub of 110 m, designed as a modern land-based turbine ([Bortolotti et al. (2019)](#ref-BCDMS...2019a)), NREL's reference turbines of 4, 5.5 and 7 MW, GE's 1.5 MW, and the Vestas V82 and V47. The Next Step Every Turbine Here gives all of them at the place.

## Choosing the Thresholds of Suitable Land

Land-restriction scenarios set their own criteria ([Ruiz et al. (2019)](#ref-RNTSZ...2019a)), and those of the tab Suitable Land in Renewable Energy Siting are its inputs: the Land Allowed, with or without cropland; the Steepest Slope, in degrees; From Built-Up, the least distance from built-up land, in metres; the Smallest Patch, in hectares; and the Hectares per MW, 3.6 by default after the capacity-weighted total area of the solar plants Ong et al. studied ([Ong et al. (2013)](#ref-OCDMH2013a)). The Next Steps Each Exclusion Alone and Suitable Land by Steepest Slope show how much each criterion weighs.

## Choosing the Lowest Voltage of Distance to the Grid

The Lowest Voltage of the tab Distance to the Grid in Renewable Energy Siting chooses the lines and substations counted, 132 kV or more by default, or every one with Any.

## Choosing the Share of Solar of Solar and Wind Together

The Share of Solar of the tab Solar and Wind Together in Renewable Energy Siting splits the capacity of the mix, 50% by default. The Next Step Every Share of Solar gives the mix at every share from 0 to 100%, to see which share gives the fewest hours or days of low output at the place.

## References

<a id="ref-BCDMS...2019a"></a>Bortolotti, P., Canet Tarres, H., Dykes, K., Merz, K., Sethuraman, L., Verelst, D. and Zahle, F. (2019). *IEA Wind TCP Task 37: Systems Engineering in Wind Energy - WP2.1 Reference Wind Turbines*. NREL/TP-5000-73492. Golden, CO: National Renewable Energy Laboratory. [doi:10.2172/1529216](https://doi.org/10.2172/1529216)

<a id="ref-Duf2020a"></a>Duffy, P. (2020). turbine-models: NLR Wind Turbine Power Curve Archive. [doi:10.11578/dc.20210112.1](https://doi.org/10.11578/dc.20210112.1)

<a id="ref-ECJRC2026a"></a>European Commission, Joint Research Centre (2026). PVGIS: Photovoltaic Geographical Information System, API Non-Interactive Service. [joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en)

<a id="ref-ESAA2022a"></a>European Space Agency and Airbus (2022). Copernicus DEM. [doi:10.5270/ESA-c5d3d65](https://doi.org/10.5270/ESA-c5d3d65)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-JCKGB2020a"></a>Jurasz, J., Canales, F. A., Kies, A., Guezgouz, M. and Beluco, A. (2020). A Review on the Complementarity of Renewable Energy Sources: Concept, Metrics, Application and Future Research Directions. *Solar Energy*, 195, 703–724. [doi:10.1016/j.solener.2019.11.087](https://doi.org/10.1016/j.solener.2019.11.087)

<a id="ref-OCDMH2013a"></a>Ong, S., Campbell, C., Denholm, P., Margolis, R. and Heath, G. (2013). *Land-Use Requirements for Solar Power Plants in the United States*. NREL/TP-6A20-56290. Golden, CO: National Renewable Energy Laboratory. [doi:10.2172/1086349](https://doi.org/10.2172/1086349)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-RNTSZ...2019a"></a>Ruiz, P., Nijs, W., Tarvydas, D., Sgobbi, A., Zucker, A., Pilli, R., Jonsson, R., Camia, A., Thiel, C., Hoyer-Klick, C., Dalla Longa, F., Kober, T., Badger, J., Volker, P., Elbersen, B. S., Brosowski, A. and Thrän, D. (2019). ENSPRESO - An Open, EU-28 Wide, Transparent and Coherent Database of Wind, Solar and Biomass Energy Potentials. *Energy Strategy Reviews*, 26, 100379. [doi:10.1016/j.esr.2019.100379](https://doi.org/10.1016/j.esr.2019.100379)

<a id="ref-ZVDDB...2022a"></a>Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F. and Arino, O. (2022). ESA WorldCover 10 m 2021 v200. [doi:10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Solar Yield](solar-yield.md) · [Wind Resource](wind-resource.md) · [Suitable Land](suitable-land.md) · [Distance to the Grid](grid-distance.md) · [Existing Plants](existing-plants.md) · [Complementarity](complementarity.md)
