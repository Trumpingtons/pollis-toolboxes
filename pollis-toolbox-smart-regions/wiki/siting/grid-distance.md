# Distance to the Grid

## OpenStreetMap's Power Network

OpenStreetMap is a map made by a knowledge collective of contributors, free to use, editable and licensed under new copyright schemes ([Haklay and Weber (2008)](#ref-HW2008a)); the Overpass API is a database engine to query its data ([Olbricht (2026)](#ref-Olb2026a)), by tag within a bounding box ([OpenStreetMap Wiki contributors (2026)](#ref-OSMWC2026b)). The function `osm_power` of SmartRegions.jl asks it for the features tagged power over the square, and writes the lines, minor lines and cables, the substations, the plants and the generators as tables; the tab Distance to the Grid of the panel Renewable Energy Siting reads the lines and the substations.

## Voltages

The function `osm_power` of SmartRegions.jl takes the voltage tagged on a line or a substation, in volts, the highest when several are given separated by semicolons, in kV, and leaves it empty when there is none; the tab Distance to the Grid of Renewable Energy Siting gives the km of lines and the substations of each voltage, and counts those of the Lowest Voltage or more, or every one with Any. The Next Step Lines Without a Voltage gives those without one.

## Cells Under the Lines

The function `utm_grid` of SmartRegions.jl lays a grid of cells of 100 m of the place's UTM zone over the square, and `burned_cells` marks the cells a line crosses and the cells a substation touches, a small substation falling within a single cell. The tab Distance to the Grid of Renewable Energy Siting marks them for the lines and the substations of the Lowest Voltage or more.

## The Exact Euclidean Distance Transform

Felzenszwalb and Huttenlocher describe linear-time algorithms for distance transforms of sampled functions, of which a simple and fast method for the Euclidean distance transform of a binary image is a consequence ([Felzenszwalb and Huttenlocher (2012)](#ref-FH2012a)). The function `distance_to` of SmartRegions.jl applies it along the columns and then the rows of the grid, giving each cell the distance from its centre to the centre of the nearest marked cell, and the tab Distance to the Grid of Renewable Energy Siting gives the median, the distance within which 90% of the cells lie, and the share of the cells within 1, 2, 5, 10 and 20 km of a line and of a substation.

## Straight-Line Distances

The distances of the tab Distance to the Grid in Renewable Energy Siting are straight lines on the grid, not the route a connection would take, and count only the lines and substations within the square. The Next Step Plants and Their Nearest Substation gives the distance from the centre of each plant to the centre of the nearest substation, on the ellipsoid.

## References

<a id="ref-FH2012a"></a>Felzenszwalb, P. F. and Huttenlocher, D. P. (2012). Distance Transforms of Sampled Functions. *Theory of Computing*, 8(1), 415–428. [doi:10.4086/toc.2012.v008a019](https://doi.org/10.4086/toc.2012.v008a019)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-Olb2026a"></a>Olbricht, R. (2026). Overpass API. [github.com/drolbr/Overpass-API](https://github.com/drolbr/Overpass-API)

<a id="ref-OSMWC2026b"></a>OpenStreetMap Wiki contributors (2026). Overpass API/Overpass QL. [wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Existing Plants](existing-plants.md)
