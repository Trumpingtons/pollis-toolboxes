# Renewable Energy Siting — Overview

## Where to Put Solar and Wind Power

The panel Renewable Energy Siting looks at a place as a site for solar and wind power: how much energy the sun and the wind bring there, how much land could hold a plant, how far the grid is, what has already been built, and whether the two sources fill each other's gaps. Its six tabs, Solar Yield, Wind Resource, Suitable Land, Distance to the Grid, Existing Plants and Solar and Wind Together, read open data that needs no account: PVGIS ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)), ERA5 ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), the Copernicus DEM ([European Space Agency and Airbus (2022)](#ref-ESAA2022a)), ESA WorldCover ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)) and OpenStreetMap ([Haklay and Weber (2008)](#ref-HW2008a)).

## The Solar Resource

PVGIS, the Photovoltaic Geographical Information System of the European Commission's Joint Research Centre, gives the hourly radiation and the hourly output of a photovoltaic system of a given peak power, losses and mounting at a point ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)), from radiation databases derived from satellite data ([Huld, Müller and Gambardella (2012)](#ref-HMG2012a)). The tab Solar Yield of Renewable Energy Siting gives the output of 1 kWp fixed and on two kinds of tracker; the wiki Solar Yield describes it.

## The Wind Resource

The Weibull distribution represents the frequency distribution of wind speed by a scale factor and a shape factor, estimated from simple wind statistics ([Justus et al. (1978)](#ref-JHMG1978a)) or by maximum likelihood from a series of speeds ([Seguro and Lambert (2000)](#ref-SL2000a)). The tab Wind Resource of Renewable Energy Siting fits it to ERA5's hourly wind at 100 m, and gives a turbine's output from its power curve; the wiki Wind Resource describes it.

## Land for Solar Parks

Estimates of the potential of renewable energy set aside the land that cannot or should not hold a plant: ENSPRESO develops GIS-based land-restriction scenarios for wind and solar across the European Union ([Ruiz et al. (2019)](#ref-RNTSZ...2019a)), and the land a solar plant takes per MW was measured for the plants of the United States ([Ong et al. (2013)](#ref-OCDMH2013a)). The tab Suitable Land of Renewable Energy Siting excludes land cover, slope, the surroundings of built-up land and protected areas; the wiki Suitable Land describes it.

## The Grid and the Plants Already Built

OpenStreetMap is a map made by its contributors, free to use and editable ([Haklay and Weber (2008)](#ref-HW2008a)), which maps power lines, substations, plants and generators, read through the Overpass API ([Olbricht (2026)](#ref-Olb2026a)). The tab Distance to the Grid of Renewable Energy Siting gives the distance from the land to the nearest line and substation, and the tab Existing Plants the plants of each source; the wikis Distance to the Grid and Existing Plants describe them.

## Solar and Wind in One Place

The operation of a hybrid of two renewable sources, such as wind and solar, rests on their complementary nature, which can be temporal, spatial or both ([Jurasz et al. (2020)](#ref-JCKGB2020a)). The tab Solar and Wind Together of Renewable Energy Siting puts the hourly output of both in the same place side by side; the wiki Complementarity describes it.

## How the Tabs of Renewable Energy Siting Fit Together

The tabs of Renewable Energy Siting go from the resource to the land and the grid. Solar Yield and Wind Resource say how much energy a place offers, and Solar and Wind Together how the two sources behave hour by hour. Suitable Land says how much of a place could hold a solar park, Distance to the Grid how far that land is from a line or substation, and Existing Plants what is already built, with the hectares per MW of the plants it maps.

## References

<a id="ref-ECJRC2026a"></a>European Commission, Joint Research Centre (2026). PVGIS: Photovoltaic Geographical Information System, API Non-Interactive Service. [joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en)

<a id="ref-ESAA2022a"></a>European Space Agency and Airbus (2022). Copernicus DEM. [doi:10.5270/ESA-c5d3d65](https://doi.org/10.5270/ESA-c5d3d65)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-HMG2012a"></a>Huld, T., Müller, R. and Gambardella, A. (2012). A new solar radiation database for estimating PV performance in Europe and Africa. *Solar Energy*, 86(6), 1803–1815. [doi:10.1016/j.solener.2012.03.006](https://doi.org/10.1016/j.solener.2012.03.006)

<a id="ref-JCKGB2020a"></a>Jurasz, J., Canales, F. A., Kies, A., Guezgouz, M. and Beluco, A. (2020). A Review on the Complementarity of Renewable Energy Sources: Concept, Metrics, Application and Future Research Directions. *Solar Energy*, 195, 703–724. [doi:10.1016/j.solener.2019.11.087](https://doi.org/10.1016/j.solener.2019.11.087)

<a id="ref-JHMG1978a"></a>Justus, C. G., Hargraves, W. R., Mikhail, A. and Graber, D. (1978). Methods for Estimating Wind Speed Frequency Distributions. *Journal of Applied Meteorology*, 17(3), 350–353. [doi:10.1175/1520-0450(1978)017<0350:mfewsf>2.0.co;2](https://doi.org/10.1175/1520-0450(1978)017<0350:mfewsf>2.0.co;2)

<a id="ref-Olb2026a"></a>Olbricht, R. (2026). Overpass API. [github.com/drolbr/Overpass-API](https://github.com/drolbr/Overpass-API)

<a id="ref-OCDMH2013a"></a>Ong, S., Campbell, C., Denholm, P., Margolis, R. and Heath, G. (2013). *Land-Use Requirements for Solar Power Plants in the United States*. NREL/TP-6A20-56290. Golden, CO: National Renewable Energy Laboratory. [doi:10.2172/1086349](https://doi.org/10.2172/1086349)

<a id="ref-RNTSZ...2019a"></a>Ruiz, P., Nijs, W., Tarvydas, D., Sgobbi, A., Zucker, A., Pilli, R., Jonsson, R., Camia, A., Thiel, C., Hoyer-Klick, C., Dalla Longa, F., Kober, T., Badger, J., Volker, P., Elbersen, B. S., Brosowski, A. and Thrän, D. (2019). ENSPRESO - An Open, EU-28 Wide, Transparent and Coherent Database of Wind, Solar and Biomass Energy Potentials. *Energy Strategy Reviews*, 26, 100379. [doi:10.1016/j.esr.2019.100379](https://doi.org/10.1016/j.esr.2019.100379)

<a id="ref-SL2000a"></a>Seguro, J. V. and Lambert, T. W. (2000). Modern Estimation of the Parameters of the Weibull Wind Speed Distribution for Wind Energy Analysis. *Journal of Wind Engineering and Industrial Aerodynamics*, 85(1), 75–84. [doi:10.1016/s0167-6105(99)00122-1](https://doi.org/10.1016/s0167-6105(99)00122-1)

<a id="ref-ZVDDB...2022a"></a>Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F. and Arino, O. (2022). ESA WorldCover 10 m 2021 v200. [doi:10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221)

## See Also
- [Factsheet](factsheet.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Solar Yield](solar-yield.md) · [Wind Resource](wind-resource.md) · [Suitable Land](suitable-land.md) · [Distance to the Grid](grid-distance.md) · [Existing Plants](existing-plants.md) · [Complementarity](complementarity.md)
