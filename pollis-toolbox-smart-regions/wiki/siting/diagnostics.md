# Renewable Energy Siting — Diagnostics

## Gross Output of Wind

The tabs Wind Resource and Solar and Wind Together of Renewable Energy Siting give a turbine's output from its power curve ([Duffy (2020)](#ref-Duf2020a)) at each hour's speed, with no losses for the wakes of other turbines, the availability of the turbine or the electrical system, and no correction for the density of the air: a gross capacity factor. The output of solar from PVGIS is net of the System Losses ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)), so the two are not alike.

## A Reanalysis, Not a Measurement at the Site

ERA5 has a horizontal resolution of 31 km ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), and Open-Meteo serves it on a grid of 0.25° ([Open-Meteo (2026)](#ref-Ope2026b)): the wind of the tabs Wind Resource and Solar and Wind Together of Renewable Energy Siting is that of a cell of ERA5's grid, not of a hill or a coast within it. The Next Step Output by Month of Wind Resource gives the capacity factor of each year, which shows how much it varies from year to year.

## The Power Law Between 10 m and the Hub

Peterson and Hennessey found the wind power at typical hub heights to lie within 1.4 to 4 times that at about 10 m over the likely range of the exponent of a power law ([Peterson and Hennessey (1978)](#ref-PH1978a)). The tabs Wind Resource and Solar and Wind Together of Renewable Energy Siting take one exponent for the place from the mean speeds of ERA5 at 10 m and 100 m, the same at every hour.

## The Copernicus DEM Is a Surface Model

The Copernicus DEM is a digital surface model, which represents the surface of the Earth including buildings, infrastructure and vegetation ([European Space Agency and Airbus (2022)](#ref-ESAA2022a)). The slope of the tab Suitable Land of Renewable Energy Siting is that of this surface, so that the edge of a wood or a row of buildings can appear as a slope; the cells on the edge of the square have no slope and are left out, which the Next Step Each Exclusion Alone counts.

## The Classes of a Map

ESA WorldCover's maps of 2020 and 2021 were produced with different versions of its algorithm ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)), and any map of land cover classes some cells wrongly. The tab Suitable Land of Renewable Energy Siting excludes cells by the class WorldCover gives them, read on cells of 30 m; built-up land it misses is not set aside, and land it takes for built-up is.

## What OpenStreetMap Maps

OpenStreetMap is made by its contributors ([Haklay and Weber (2008)](#ref-HW2008a)), so what it maps of a place depends on what they have mapped: a line without its voltage, a plant without its output, a protected area not drawn. The tabs Suitable Land, Distance to the Grid and Existing Plants of Renewable Energy Siting count what OpenStreetMap has; the Next Steps Lines Without a Voltage and What the Tags Leave Out give what is missing.

## The Edge of the Square

The tabs Suitable Land, Distance to the Grid and Existing Plants of Renewable Energy Siting read a square around the place. A line or substation just outside it is not counted, so the distance to the grid near the edge of the square can be longer than it is, and a patch of land cut by the edge counts only its part inside.

## References

<a id="ref-Duf2020a"></a>Duffy, P. (2020). turbine-models: NLR Wind Turbine Power Curve Archive. [doi:10.11578/dc.20210112.1](https://doi.org/10.11578/dc.20210112.1)

<a id="ref-ECJRC2026a"></a>European Commission, Joint Research Centre (2026). PVGIS: Photovoltaic Geographical Information System, API Non-Interactive Service. [joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en)

<a id="ref-ESAA2022a"></a>European Space Agency and Airbus (2022). Copernicus DEM. [doi:10.5270/ESA-c5d3d65](https://doi.org/10.5270/ESA-c5d3d65)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-PH1978a"></a>Peterson, E. W. and Hennessey, J. P. (1978). On the Use of Power Laws for Estimates of Wind Power Potential. *Journal of Applied Meteorology*, 17(3), 390–394. [doi:10.1175/1520-0450(1978)017<0390:otuopl>2.0.co;2](https://doi.org/10.1175/1520-0450(1978)017<0390:otuopl>2.0.co;2)

<a id="ref-ZVDDB...2022a"></a>Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F. and Arino, O. (2022). ESA WorldCover 10 m 2021 v200. [doi:10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Decision Guide](decision-guide.md) · [Wind Resource](wind-resource.md) · [Suitable Land](suitable-land.md) · [Distance to the Grid](grid-distance.md)
