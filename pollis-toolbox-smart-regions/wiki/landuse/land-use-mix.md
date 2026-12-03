# Land Use Mix

## Land-Use Diversity and Travel

Cervero and Kockelman studied how three dimensions of the built environment, density, diversity of land uses and pedestrian-oriented design, relate to the travel demand of residents of the San Francisco Bay Area, with an entropy index among their measures of land-use diversity ([Cervero and Kockelman (1997)](#ref-CK1997a)). The tab Land Use Mix of Land Use and Spatial Planning computes that index in each cell of a grid around a place.

## The Entropy Index

The entropy index of land-use mix is minus the sum, over the land uses, of each use's share of the area times the natural logarithm of that share, divided by the natural logarithm of the number of uses ([Cervero and Kockelman (1997)](#ref-CK1997a); [Song, Merlin and Rodriguez (2013)](#ref-SMR2013a)). It is 0 when one use takes all the area and 1 when all the uses have equal areas. The function `land_use_mix` of SmartRegions.jl computes it; a use with no area adds nothing to the sum, and the number of uses is that of the uses considered, not of those present.

## Comparing Measures of Land Use Mix

Song, Merlin and Rodriguez compared measures of urban land use mix, among them entropy-based indices, with an account of what each measures and of the relations among them ([Song, Merlin and Rodriguez (2013)](#ref-SMR2013a)). The entropy index depends on which uses are counted and on the size of the area it is computed over; the tab Land Use Mix of Land Use and Spatial Planning counts residential, commercial, retail and industrial land, and sets the area by its Cell.

## The Land Use of OpenStreetMap

OpenStreetMap is a set of map data, free to use and editable, that contributors edit collaboratively ([Haklay and Weber (2008)](#ref-HW2008a)). The tab Land Use Mix of Land Use and Spatial Planning reads the features with the key landuse around the place from the Overpass API with the function `osm_overpass` of SmartRegions.jl ([OpenStreetMap Wiki contributors (2026)](#ref-OSMWC2026b)), and their polygons with `osm_read`; their areas are measured in metres in the UTM zone of the place. The Next Step Land Uses Read lists every land use read, those outside the four of the mix among them.

## The Grid of Cells

The tab Land Use Mix of Land Use and Spatial Planning lays a grid of square cells of the Cell's side over the square of the Distance around the place, and intersects each cell with the polygons of each use. A cell with none of the four uses has no entropy and is left out. The Next Step Mix by Distance gives the mean entropy and the area of each use in rings of 500 m from the place, and Most Mixed Cells the ten cells of highest entropy.

## References

<a id="ref-CK1997a"></a>Cervero, R. and Kockelman, K. (1997). Travel demand and the 3Ds: Density, diversity, and design. *Transportation Research Part D: Transport and Environment*, 2(3), 199–219. [doi:10.1016/S1361-9209(97)00009-6](https://doi.org/10.1016/S1361-9209(97)00009-6)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-OSMWC2026b"></a>OpenStreetMap Wiki contributors (2026). Overpass API/Overpass QL. [wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)

<a id="ref-SMR2013a"></a>Song, Y., Merlin, L. and Rodriguez, D. (2013). Comparing measures of urban land use mix. *Computers, Environment and Urban Systems*, 42, 1–13. [doi:10.1016/j.compenvurbsys.2013.08.001](https://doi.org/10.1016/j.compenvurbsys.2013.08.001)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Building Density](building-density.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
