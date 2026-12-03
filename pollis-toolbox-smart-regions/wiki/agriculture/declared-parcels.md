# Declared Parcels

## The Registre Parcellaire Graphique

The Registre parcellaire graphique (RPG) is the database of the agricultural parcels that farmers in France declare each year for the payments of the Common Agricultural Policy, published anonymised by IGN, the French institute of geographic and forest information ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)). From 2015 it gives each parcel's outline, area, declared crop and group of crops, a vintage for each year, under the Licence Ouverte Etalab 2.0. The tab Crop Parcels of Precision Agriculture reads it with the function `rpg_parcels` of SmartRegions.jl.

## Reading the Parcels from the Géoplateforme

The vintages of the Registre parcellaire graphique are served by the WFS of IGN's Géoplateforme, without an account ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)). The function `rpg_parcels` of SmartRegions.jl asks it for the parcels of each year that cross a box around the place, page by page, and keeps each page as a GeoJSON file in the folder agriculture, so a second run of the tabs Crop Parcels, Crop Rotation, Crop Vigour, Management Zones or Soil of the Field of Precision Agriculture asks the server only for what it has not read. A parcel crossing the edge of the box is read whole.

## Crops and Groups of Crops

Each parcel of the Registre parcellaire graphique carries the code of its declared crop, such as BTH for winter soft wheat, and the code of its group of crops, such as 1 for soft wheat or 4 for other cereals ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)). The function `rpg_parcels` of SmartRegions.jl joins the crop codes to their names, in French as IGN gives them, and the group codes to names in English. The tab Crop Parcels of Precision Agriculture sums the land of each group and lists the ten crops with the most land.

## Parcels Are Declarations, Not Observations

The Registre parcellaire graphique records what farmers declared for the payments of the Common Agricultural Policy ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)). Land for which no payment is claimed may be missing, and a parcel's crop is the main crop declared for the year. The tab Crop Parcels of Precision Agriculture shows the declared farmland, not all the farmland, around a place.

## Parcels Change from Year to Year

A parcel of the Registre parcellaire graphique is drawn for the year it is declared, and its identifier belongs to that vintage ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)): fields are divided, merged and redrawn, and the same land has a different parcel, with a different identifier, in another year. This is why the tab Crop Rotation of Precision Agriculture follows points rather than parcels, and why the tabs Crop Vigour and Management Zones take the parcel declared at the place in the season's year.

## Land Parcels and Crop Sequences

Records of parcels kept year after year by the administration of agricultural payments have been used to follow crop sequences over whole regions: Leteinturier and colleagues superimposed successive land parcel plans in a geographic information system to map a crop sequence indicator for Wallonia ([Leteinturier et al. (2006)](#ref-LHLQO2006a)), and Stein and Steinmann typified seven-year crop sequences in Lower Saxony from administrative time series ([Stein and Steinmann (2018)](#ref-SS2018a)). The tab Crop Rotation of Precision Agriculture follows the same approach with the Registre parcellaire graphique.

## References

<a id="ref-IGN2026c"></a>Institut national de l'information géographique et forestière (2026). Registre parcellaire graphique (RPG). [geoservices.ign.fr/rpg](https://geoservices.ign.fr/rpg)

<a id="ref-LHLQO2006a"></a>Leteinturier, B., Herman, J. L., de Longueville, F., Quintin, L. and Oger, R. (2006). Adaptation of a crop sequence indicator based on a land parcel management system. *Agriculture, Ecosystems & Environment*, 112(4), 324–334. [doi:10.1016/j.agee.2005.07.011](https://doi.org/10.1016/j.agee.2005.07.011)

<a id="ref-SS2018a"></a>Stein, S. and Steinmann, H.-H. (2018). Identifying crop rotation practice by the typification of crop sequence patterns for arable farming systems – A case study from Central Europe. *European Journal of Agronomy*, 92, 30–40. [doi:10.1016/j.eja.2017.09.010](https://doi.org/10.1016/j.eja.2017.09.010)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Crop Rotation](crop-rotation.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
