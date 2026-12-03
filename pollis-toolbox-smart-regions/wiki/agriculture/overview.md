# Precision Agriculture — Overview

## Precision Agriculture

Precision agriculture manages the variability of soils and crops within and between fields rather than treating a field as uniform: Zhang, Wang and Wang reviewed its development worldwide, from the variability of natural resources and its management, management zones and the impact on farm profitability and the environment, to sensors, controls, remote sensing and the management of information ([Zhang, Wang and Wang (2002)](#ref-ZWW2002a)). The panel Precision Agriculture builds six of its views from open data that needs no account: the land declared around a place, the rotation of crops on it, the vigour of a field seen from a satellite, zones within the field, the weather of the season and the soil under the field.

## Remote Sensing of Fields

Mulla reviewed twenty-five years of remote sensing in precision agriculture: from sensors of soil organic matter to satellite, aerial and handheld sensors, from a few visible and near-infrared bands to hyperspectral imagery, from cells of hundreds of metres to less than a metre, and from single images to images taken many times a season for the management of soils, crops and pests ([Mulla (2013)](#ref-Mul2013a)). The tabs Crop Vigour and Management Zones of Precision Agriculture read the Sentinel-2 mission, whose Multi Spectral Instrument has 13 bands at 10 m to 60 m ([Drusch et al. (2012)](#ref-DDCCF...2012a)), in its Level-2A product, corrected for the atmosphere by Sen2Cor, with a scene classification of each cell ([Main-Knorn et al. (2017)](#ref-MPLDM...2017a)).

## Declared Parcels

Farmers in France declare each year the parcels and crops for which they claim the payments of the Common Agricultural Policy, and IGN publishes these declarations, anonymised, as the Registre parcellaire graphique: from 2015 the outline, area, crop and group of crops of each parcel, a vintage a year ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)). The tab Crop Parcels of Precision Agriculture reads a year of it around a place; the wiki Declared Parcels describes the data.

## Crop Rotation

Successive years of declared parcels, laid one over another, show the sequence of crops on the same land. Leteinturier and colleagues computed a crop sequence indicator from successive land parcel plans superimposed in a geographic information system, for the whole of Wallonia ([Leteinturier et al. (2006)](#ref-LHLQO2006a)); Stein and Steinmann typified the crop sequences of seven years in Lower Saxony by the transition frequency of crops and the combination of crops with different properties ([Stein and Steinmann (2018)](#ref-SS2018a)). The tab Crop Rotation of Precision Agriculture reads the group of crops at the points of a grid in each year; the wiki Crop Rotation describes how.

## Vegetation Indices

Tucker found the difference of the near-infrared and red radiances divided by their sum, the normalised difference vegetation index (NDVI), sensitive to the amount of photosynthetically active vegetation ([Tucker (1979)](#ref-Tuc1979a)); Gitelson and Merzlyak related reflectance near 700 nm, on the red edge, to the chlorophyll of leaves ([Gitelson and Merzlyak (1994)](#ref-GM1994a)). The tab Crop Vigour of Precision Agriculture computes both for a field's cells of 10 m at every clear date of a season; the wiki Vegetation Indices describes how.

## Management Zones

A management zone is an area of a field to which management can be tailored. Fridgen and colleagues delineated zones with fuzzy c-means, an unsupervised classification run for a range of numbers of clusters, with two performance indices to decide how many zones to make ([Fridgen et al. (2004)](#ref-FKSDW...2004a)). The tab Management Zones of Precision Agriculture runs fuzzy c-means ([Bezdek, Ehrlich and Full (1984)](#ref-BEF1984a)) on the NDVI of the field's cells through the season, for 2 to 6 zones; the wiki Management Zones describes how.

## Degree-Days and Soil

Growing degree-days sum the daily heat above a base temperature, and McMaster and Wilhelm showed that two interpretations of the same equation give different sums ([McMaster and Wilhelm (1997)](#ref-MW1997a)). The tab Growing Season of Precision Agriculture computes them from the daily temperature of the ERA5 reanalysis ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), and the tab Soil of the Field reads the soil properties that SoilGrids predicts on cells of 250 m at six depths ([Poggio et al. (2021)](#ref-PSBHK...2021a)); the wiki Degree-Days and Soil describes both.

## What Precision Agriculture Does Not Do

The panel reads data that is open and needs no account; it does not read a farm's own yield maps, soil samples or machine data. The declared parcels are those of France. Crop Vigour and Management Zones take the field to be the parcel declared at the place, so they run only where a parcel of the Registre parcellaire graphique holds it; Soil of the Field reads the box of that parcel, or the cells within 125 m of the place when there is none; Growing Season needs only the place.

## References

<a id="ref-BEF1984a"></a>Bezdek, J. C., Ehrlich, R. and Full, W. (1984). FCM: The fuzzy c-means clustering algorithm. *Computers &amp; Geosciences*, 10(2-3), 191–203. [doi:10.1016/0098-3004(84)90020-7](https://doi.org/10.1016/0098-3004(84)90020-7)

<a id="ref-DDCCF...2012a"></a>Drusch, M., Del Bello, U., Carlier, S., Colin, O., Fernandez, V., Gascon, F., Hoersch, B., Isola, C., Laberinti, P., Martimort, P., Meygret, A., Spoto, F., Sy, O., Marchese, F. and Bargellini, P. (2012). Sentinel-2: ESA's Optical High-Resolution Mission for GMES Operational Services. *Remote Sensing of Environment*, 120, 25––36. [doi:10.1016/j.rse.2011.11.026](https://doi.org/10.1016/j.rse.2011.11.026)

<a id="ref-FKSDW...2004a"></a>Fridgen, J. J., Kitchen, N. R., Sudduth, K. A., Drummond, S. T., Wiebold, W. J. and Fraisse, C. W. (2004). Management Zone Analyst (MZA). *Agronomy Journal*, 96(1), 100–108. [doi:10.2134/agronj2004.0100](https://doi.org/10.2134/agronj2004.0100)

<a id="ref-GM1994a"></a>Gitelson, A. and Merzlyak, M. N. (1994). Spectral Reflectance Changes Associated with Autumn Senescence of Aesculus hippocastanum L. and Acer platanoides L. Leaves. Spectral Features and Relation to Chlorophyll Estimation. *Journal of Plant Physiology*, 143(3), 286–292. [doi:10.1016/s0176-1617(11)81633-0](https://doi.org/10.1016/s0176-1617(11)81633-0)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-IGN2026c"></a>Institut national de l'information géographique et forestière (2026). Registre parcellaire graphique (RPG). [geoservices.ign.fr/rpg](https://geoservices.ign.fr/rpg)

<a id="ref-LHLQO2006a"></a>Leteinturier, B., Herman, J. L., de Longueville, F., Quintin, L. and Oger, R. (2006). Adaptation of a crop sequence indicator based on a land parcel management system. *Agriculture, Ecosystems & Environment*, 112(4), 324–334. [doi:10.1016/j.agee.2005.07.011](https://doi.org/10.1016/j.agee.2005.07.011)

<a id="ref-MPLDM...2017a"></a>Main-Knorn, M., Pflug, B., Louis, J., Debaecker, V., Müller-Wilm, U. and Gascon, F. (2017). Sen2Cor for Sentinel-2. *Proceedings of SPIE, Image and Signal Processing for Remote Sensing XXIII*, 1042704. [doi:10.1117/12.2278218](https://doi.org/10.1117/12.2278218)

<a id="ref-MW1997a"></a>McMaster, G. S. and Wilhelm, W. W. (1997). Growing degree-days: one equation, two interpretations. *Agricultural and Forest Meteorology*, 87(4), 291–300. [doi:10.1016/s0168-1923(97)00027-0](https://doi.org/10.1016/s0168-1923(97)00027-0)

<a id="ref-Mul2013a"></a>Mulla, D. J. (2013). Twenty five years of remote sensing in precision agriculture: Key advances and remaining knowledge gaps. *Biosystems Engineering*, 114(4), 358–371. [doi:10.1016/j.biosystemseng.2012.08.009](https://doi.org/10.1016/j.biosystemseng.2012.08.009)

<a id="ref-PSBHK...2021a"></a>Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E. and Rossiter, D. (2021). SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty. *SOIL*, 7(1), 217–240. [doi:10.5194/soil-7-217-2021](https://doi.org/10.5194/soil-7-217-2021)

<a id="ref-SS2018a"></a>Stein, S. and Steinmann, H.-H. (2018). Identifying crop rotation practice by the typification of crop sequence patterns for arable farming systems – A case study from Central Europe. *European Journal of Agronomy*, 92, 30–40. [doi:10.1016/j.eja.2017.09.010](https://doi.org/10.1016/j.eja.2017.09.010)

<a id="ref-Tuc1979a"></a>Tucker, C. J. (1979). Red and photographic infrared linear combinations for monitoring vegetation. *Remote Sensing of Environment*, 8(2), 127––150. [doi:10.1016/0034-4257(79)90013-0](https://doi.org/10.1016/0034-4257(79)90013-0)

<a id="ref-ZWW2002a"></a>Zhang, N., Wang, M. and Wang, N. (2002). Precision agriculture—a worldwide overview. *Computers and Electronics in Agriculture*, 36(2-3), 113–132. [doi:10.1016/s0168-1699(02)00096-0](https://doi.org/10.1016/s0168-1699(02)00096-0)

## See Also
- [Factsheet](factsheet.md) · [Declared Parcels](declared-parcels.md) · [Crop Rotation](crop-rotation.md) · [Vegetation Indices](vegetation-indices.md) · [Management Zones](management-zones.md) · [Degree-Days and Soil](degree-days-and-soil.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
