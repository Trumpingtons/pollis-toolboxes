# Building Density

## Density and Urban Form

Berghauser Pont and Haupt related density and urban form through measures of the density of an area and a diagram that relates them, the Spacematrix, applied to urban areas at the scales of the lot, the island, the fabric and the district ([Berghauser Pont and Haupt (2010)](#ref-BH2010a)). The tab Building Density of Land Use and Spatial Planning computes those measures in each cell of a grid around a place.

## The Measures of the Spacematrix

Berghauser Pont and Haupt measure the density of an area by the floor space index FSI, the floor area over the plan area; the ground space index GSI, the footprint of the buildings over the plan area; the mean number of storeys L, FSI over GSI; and the open space ratio OSR, the unbuilt ground over the floor area, (1 − GSI) / FSI ([Berghauser Pont and Haupt (2010)](#ref-BH2010a)). The function `spacematrix` of SmartRegions.jl computes the four from a footprint, a floor area and a plan area.

## The Spacematrix Diagram

The Spacematrix sets areas by their ground space index and floor space index, so that the mean number of storeys and the open space ratio can be read from the same diagram ([Berghauser Pont and Haupt (2010)](#ref-BH2010a)). The Next Step Spacematrix of Building Density draws each cell of the grid with its GSI across and its FSI up, coloured by its mean storeys.

## The Buildings of Overture Maps

Overture Maps publishes buildings in monthly releases of GeoParquet files, with a schema that includes their height and number of floors and the sources of each feature ([Overture Maps Foundation (2026)](#ref-OMF2026a)). The tab Building Density of Land Use and Spatial Planning reads the buildings whose centres lie within the Distance of the place with the function `overture` of SmartRegions.jl, and measures their footprints in metres in the UTM zone of the place.

## Floors From Heights

The floor area of a building is its footprint times its floors. The tab Building Density of Land Use and Spatial Planning takes a building's number of floors when Overture Maps gives one; otherwise its height over the Storey Height, rounded and at least 1; and otherwise leaves its floors unknown, so that its footprint counts in GSI but not in FSI. The Next Step Heights Check gives the share of the footprint from each of the three, and Storey Heights the floor space index with storeys of 2.8, 3, 3.3 and 3.6 m.

## The Grid of Plots

The tab Building Density of Land Use and Spatial Planning lays a grid of square cells of the Cell's side over the circle of the Distance, and keeps the cells that lie wholly within it. A building whose centre lies outside the circle is not read, even where part of it reaches a cell near the edge. Each cell is a plan area: a building across two cells counts in each with the part of its footprint inside it.

## References

<a id="ref-BH2010a"></a>Berghauser Pont, M. and Haupt, P. (2010). *Spacematrix: Space, Density and Urban Form*. Rotterdam: NAi Publishers.

<a id="ref-OMF2026a"></a>Overture Maps Foundation (2026). Overture Maps Documentation. [docs.overturemaps.org](https://docs.overturemaps.org/)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Land Use Mix](land-use-mix.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
