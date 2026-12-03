# Crop Rotation

## Crop Sequences from Yearly Declarations

A crop rotation is the order in which crops follow each other on the same land. Leteinturier and colleagues built crop sequences by superimposing successive land parcel plans in a geographic information system, and from them a crop sequence indicator mapped over Wallonia ([Leteinturier et al. (2006)](#ref-LHLQO2006a)). The tab Crop Rotation of Precision Agriculture reads the parcels of the Registre parcellaire graphique of every year from the From Year to the To Year ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)) and builds the sequence of crops of each point of a grid.

## Points Rather Than Parcels

The parcels of the Registre parcellaire graphique are redrawn every year, and their identifiers change with them ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)). The function `crop_sequences` of SmartRegions.jl lays a grid of points over the square around the place, a point every Spacing metres in the French national projection, and reads at each point the group of crops of the parcel that holds it in each year, or none. The tab Crop Rotation of Precision Agriculture keeps the points with a crop in at least one year; each point's sequence then follows the same land whatever its parcels were.

## Groups of Crops in the Sequence

The tab Crop Rotation of Precision Agriculture follows the group of crops of each point, not the crop itself: soft wheat, barley, maize, rapeseed, protein crops, temporary grassland and the other groups of the Registre parcellaire graphique ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)). Two crops of the same group, such as winter and spring barley, count as the same group, and two crops of the group other cereals, such as durum wheat and oats, as well. The Next Step Save the Sequences writes the group of each point in each year.

## Transitions Between Crops

Stein and Steinmann typified crop sequences by two characteristics of rotation practice: the transition frequency of different crops, and the combination of crops with different physical properties and growing seasons ([Stein and Steinmann (2018)](#ref-SS2018a)). The function `crop_transitions` of SmartRegions.jl counts, over all points, how often each group of crops was followed the next year by each other group. The tab Crop Rotation of Precision Agriculture gives the most common changes as a share of the year before's group, and the Next Step Changes of Crop shows them all as a heatmap.

## Changes, Repeats and the Number of Crops

The function `rotation_measures` of SmartRegions.jl counts, for the sequence of a point, the years with a crop declared, the number of different groups of crops, the changes from one group to another between consecutive years, the repeats of the same group in consecutive years, and the longest run of one group. The tab Crop Rotation of Precision Agriculture gives the share of points with a crop every year by their number of groups, the Next Step Diversity Map shows the number of groups of each point, and Crops That Follow Themselves gives the share of each group followed by itself.

## Crops That Follow Themselves

A group of crops followed by itself on the same land year after year is grown in monoculture there, or is a perennial crop. In the tab Crop Rotation of Precision Agriculture, permanent grassland, orchards and vineyards follow themselves by their nature, and arable crops that do are grown continuously on that land. Stein and Steinmann found continuous cropping at one end of the range of crop sequence types of Lower Saxony and extremely diversified sequences at the other ([Stein and Steinmann (2018)](#ref-SS2018a)).

## Years Without a Crop

A point of the grid of Crop Rotation of Precision Agriculture has no crop in a year when no parcel declared that year holds it: the land was not declared, it is a road, a farmyard or a hedge, or the edge of a parcel was drawn differently that year. The function `crop_transitions` of SmartRegions.jl counts only pairs of consecutive years with a crop in both, and the Next Step Years Without a Crop counts the points by the years in which they had one.

## References

<a id="ref-IGN2026c"></a>Institut national de l'information géographique et forestière (2026). Registre parcellaire graphique (RPG). [geoservices.ign.fr/rpg](https://geoservices.ign.fr/rpg)

<a id="ref-LHLQO2006a"></a>Leteinturier, B., Herman, J. L., de Longueville, F., Quintin, L. and Oger, R. (2006). Adaptation of a crop sequence indicator based on a land parcel management system. *Agriculture, Ecosystems & Environment*, 112(4), 324–334. [doi:10.1016/j.agee.2005.07.011](https://doi.org/10.1016/j.agee.2005.07.011)

<a id="ref-SS2018a"></a>Stein, S. and Steinmann, H.-H. (2018). Identifying crop rotation practice by the typification of crop sequence patterns for arable farming systems – A case study from Central Europe. *European Journal of Agronomy*, 92, 30–40. [doi:10.1016/j.eja.2017.09.010](https://doi.org/10.1016/j.eja.2017.09.010)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Declared Parcels](declared-parcels.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
