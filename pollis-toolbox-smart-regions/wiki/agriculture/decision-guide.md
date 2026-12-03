# Precision Agriculture — Decision Guide

## Which Tab of Precision Agriculture to Use

| Question | Tab | Data |
|---|---|---|
| Which crops are grown around a place in a year, on how much land, in parcels of what size? | Crop Parcels | The Registre parcellaire graphique ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)) |
| Which crop follows which on the same land, how often a crop follows itself, and how many crops the land carries over the years? | Crop Rotation | The same, every year from the From Year to the To Year |
| How did a field's vigour grow and fall through a season, and how much did it vary within the field? | Crop Vigour | Sentinel-2 Level-2A from Earth Search ([Element 84 (2026)](#ref-E2026a)) |
| Which parts of the field behave alike, to manage them apart, and into how many zones does it divide? | Management Zones | The same scenes, clustered by fuzzy c-means ([Bezdek, Ehrlich and Full (1984)](#ref-BEF1984a)) |
| Was the season warmer, wetter or harsher than the years 1991 to 2020, month by month? | Growing Season | ERA5 ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), through Open-Meteo ([Open-Meteo (2026)](#ref-Ope2026b)) |
| What are the texture, organic carbon, pH and other properties of the soil under the field down to 2 m? | Soil of the Field | SoilGrids 2.0 ([Poggio et al. (2021)](#ref-PSBHK...2021a)) |

## Choosing the Place of Precision Agriculture

The Longitude and Latitude of Precision Agriculture set the place: the centre of the square of Crop Parcels and Crop Rotation, the point whose parcel is the field of Crop Vigour, Management Zones and Soil of the Field, and the point whose weather Growing Season reads. The Registre parcellaire graphique covers France ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)), so the tabs that read parcels need a place in France on declared farmland; the Next Step Crop Map of Crop Parcels shows the parcels around it, to move the place onto a field.

## Choosing the Year, Radius and Spacing of Crop Parcels and Crop Rotation

The Year of Crop Parcels and the From Year and To Year of Crop Rotation in Precision Agriculture are among the vintages of the Registre parcellaire graphique from 2015 ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)). The Radius, in km, sets the half side of the square; a larger square reads more pages of the WFS each year. The Spacing of Crop Rotation, in metres, sets the distance between the points of the grid: a finer grid follows narrow fields better and takes longer, and Stein and Steinmann typified sequences of seven years ([Stein and Steinmann (2018)](#ref-SS2018a)), so a span of that length or longer shows rotations whole.

## Choosing the Season and Clear Share of Crop Vigour and Management Zones

The From and To dates of Crop Vigour and Management Zones in Precision Agriculture set the season: for a winter cereal, from the end of winter to the harvest shows the growth to the peak and the senescence after it. The year of the From date sets the year of the parcel taken as the field. The Scene Cloud sets the most cloud of a whole tile for a scene to be read, and the Clear Share the least share of the field's cells clear for a date to be kept: a lower Clear Share keeps more dates, with more cells missing on each ([Main-Knorn et al. (2017)](#ref-MPLDM...2017a)). A season with few clear dates, as a wet spring can give, leaves the series of Crop Vigour sparse and the zones of Management Zones built on few dates.

## Choosing the Number of Zones of Management Zones

Fridgen and colleagues ran fuzzy c-means for a range of numbers of zones and read two indices to decide how many to use ([Fridgen et al. (2004)](#ref-FKSDW...2004a)). The tab Management Zones of Precision Agriculture gives the sharing and entropy of 2 to 6 zones, and the Next Step Choosing the Number of Zones draws them: a number at which both are low divides the field into zones whose cells belong clearly to one. The Zones input then sets the number shown on the map; a number of zones a farm can manage apart, with its machines and its inputs, is also a reason for the choice.

## Choosing the Sowing, Harvest, Base and Method of Growing Season

The Sowing and Harvest of Growing Season in Precision Agriculture set the days summed, and the same days of each year from 1991 to 2020 are the normal. The Base, in °C, is the temperature below which the crop is taken not to develop, and the Method chooses between the two computations of McMaster and Wilhelm, which differ on days when the lowest temperature is below the base ([McMaster and Wilhelm (1997)](#ref-MW1997a)); comparisons between seasons or places need the same Base and Method.

## Reading the Soil of the Field

The tab Soil of the Field of Precision Agriculture gives SoilGrids' predictions on cells of 250 m over the box of the field ([Poggio et al. (2021)](#ref-PSBHK...2021a)), with the texture class of the Soil Survey Manual ([Soil Science Division Staff (2017)](#ref-SSDS2017a)). It reads best as the soil of the area around the field; differences within the field are better read from Crop Vigour and Management Zones, or from samples of the soil.

## References

<a id="ref-BEF1984a"></a>Bezdek, J. C., Ehrlich, R. and Full, W. (1984). FCM: The fuzzy c-means clustering algorithm. *Computers &amp; Geosciences*, 10(2-3), 191–203. [doi:10.1016/0098-3004(84)90020-7](https://doi.org/10.1016/0098-3004(84)90020-7)

<a id="ref-E2026a"></a>Element 84 (2026). Earth Search: Sentinel-2 Level-2A. [element84.com/earth-search](https://element84.com/earth-search/)

<a id="ref-FKSDW...2004a"></a>Fridgen, J. J., Kitchen, N. R., Sudduth, K. A., Drummond, S. T., Wiebold, W. J. and Fraisse, C. W. (2004). Management Zone Analyst (MZA). *Agronomy Journal*, 96(1), 100–108. [doi:10.2134/agronj2004.0100](https://doi.org/10.2134/agronj2004.0100)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-IGN2026c"></a>Institut national de l'information géographique et forestière (2026). Registre parcellaire graphique (RPG). [geoservices.ign.fr/rpg](https://geoservices.ign.fr/rpg)

<a id="ref-MPLDM...2017a"></a>Main-Knorn, M., Pflug, B., Louis, J., Debaecker, V., Müller-Wilm, U. and Gascon, F. (2017). Sen2Cor for Sentinel-2. *Proceedings of SPIE, Image and Signal Processing for Remote Sensing XXIII*, 1042704. [doi:10.1117/12.2278218](https://doi.org/10.1117/12.2278218)

<a id="ref-MW1997a"></a>McMaster, G. S. and Wilhelm, W. W. (1997). Growing degree-days: one equation, two interpretations. *Agricultural and Forest Meteorology*, 87(4), 291–300. [doi:10.1016/s0168-1923(97)00027-0](https://doi.org/10.1016/s0168-1923(97)00027-0)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-PSBHK...2021a"></a>Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E. and Rossiter, D. (2021). SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty. *SOIL*, 7(1), 217–240. [doi:10.5194/soil-7-217-2021](https://doi.org/10.5194/soil-7-217-2021)

<a id="ref-SSDS2017a"></a>Soil Science Division Staff (2017). Soil Survey Manual. [www.nrcs.usda.gov/resources/guides-and-instructions/soil-survey-manual](https://www.nrcs.usda.gov/resources/guides-and-instructions/soil-survey-manual)

<a id="ref-SS2018a"></a>Stein, S. and Steinmann, H.-H. (2018). Identifying crop rotation practice by the typification of crop sequence patterns for arable farming systems – A case study from Central Europe. *European Journal of Agronomy*, 92, 30–40. [doi:10.1016/j.eja.2017.09.010](https://doi.org/10.1016/j.eja.2017.09.010)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Declared Parcels](declared-parcels.md) · [Crop Rotation](crop-rotation.md) · [Vegetation Indices](vegetation-indices.md) · [Management Zones](management-zones.md) · [Degree-Days and Soil](degree-days-and-soil.md) · [Diagnostics](diagnostics.md)
