# Land Use and Spatial Planning — Diagnostics

## Names of Urban Centres

The GHS Urban Centre Database 2025 names each urban centre in English and gives its country ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a)). The tabs Urban Growth and Land Use Efficiency of Land Use and Spatial Planning stop when no centre of the Country has the City's name, or when several have it; the Next Step Centres of the Country of Urban Growth lists the centres with their names as the database writes them and their ids.

## Epochs Observed and Epochs Interpolated

The GHSL Data Package 2023 distinguishes the epochs observed by satellite from those interpolated or extrapolated, among them the projections of 2025 and 2030 ([European Commission (2024)](#ref-EC2024a)). Changes in the tabs Urban Growth, Land Use Efficiency and Growth Simulation of Land Use and Spatial Planning between two interpolated epochs follow the interpolation; the Check Epoch of Growth Simulation is best an epoch near an observation.

## Ratios Written as Text

The CSV of the theme SDG of the GHS Urban Centre Database 2025 writes ratios of land use efficiency beyond 5 and below −5 as >5 and <-5. The tab Land Use Efficiency of Land Use and Spatial Planning keeps that text, and the Next Step Values Beyond ±5 gives the two rates of those periods, from which the ratio can be read. The metadata of SDG 11.3.1 notes the limitations of the ratio when population growth is zero or negative ([United Nations Human Settlements Programme (2025)](#ref-UNH2025a)).

## Cells Near the Built From Level

The tab Growth Simulation of Land Use and Spatial Planning counts a cell of 100 m as built when its built-up surface reaches the Built From share of the cell. A cell just below the level at one epoch and just above it at the next is counted as converted, though its built-up surface changed little. The Next Step Grid Check counts, for each epoch, the cells within 5 points of the level, and the cells built at one epoch and not at a later one.

## Tiles of the Grid

The grids of the Global Human Settlement Layer are published in tiles of 1,000 km in World Mollweide ([Pesaresi and Politis (2023)](#ref-PP2023a)). The function `ghsl_grid` of SmartRegions.jl puts together the tiles that the square around the place crosses; a tile the Joint Research Centre does not publish, all sea, and a cell without data read as no built-up surface. Each tile is a download of several tens of megabytes, kept for each epoch in the folder landuse.

## Overlapping Land Uses

Polygons of land use in OpenStreetMap can overlap, and the tab Land Use Mix of Land Use and Spatial Planning sums the area of each polygon in each cell, so overlapping polygons are counted twice. The Next Step Land Uses Read compares the summed area of the four uses of the mix with the area of their union. Features with the key landuse that are not polygons, such as points, are left out.

## Land Use Tags Describe Areas, Not Buildings

The key landuse of OpenStreetMap describes what land is used for, and the tab Land Use Mix of Land Use and Spatial Planning counts the area of residential, commercial, retail and industrial land. Shops or offices on the ground floor of a residential area count as residential land unless they are mapped as land of their own, so the entropy index measures the mix of mapped land, not of activities in buildings.

## Buildings Without Heights

Overture Maps gives a height and a number of floors for some buildings and not others ([Overture Maps Foundation (2026)](#ref-OMF2026a)). The tab Building Density of Land Use and Spatial Planning counts the buildings with a number of floors, with a height and with neither, and the Next Step Heights Check gives the share of the footprint of each and the dataset each building comes from. The floor space index is low where much of the footprint has neither.

## The Overpass API Busy

The tab Land Use Mix of Land Use and Spatial Planning reads the land use from the Overpass API ([OpenStreetMap Wiki contributors (2026)](#ref-OSMWC2026b)). When the server is busy, the function `osm_overpass` of SmartRegions.jl tries again after a pause, and reports it; the file it writes is kept in the folder landuse for that place and Distance, so a second run does not ask the server again.

## References

<a id="ref-EC2024a"></a>European Commission (2024). *GHSL Data Package 2023*. Luxembourg: Publications Office of the European Union. [doi:10.2760/098587](https://doi.org/10.2760/098587)

<a id="ref-MMFSG...2024a"></a>Mari Rivero, I., Melchiorri, M., Florio, P., Schiavina, M., Goch, K., Politis, P., Uhl, J. H., Pesaresi, M., Maffenini, L., Sulis, P., Crippa, M., Guizzardi, D., Pisoni, E., Belis, C., Jacome Felix Oom, D., Branco, A., Mwaniki, D., Kochulem, E., Githira, D., Carioli, A., Ehrlich, D., Tommasi, P., Kemper, T. and Dijkstra, L. (2024). GHS-UCDB R2024A - GHS Urban Centre Database 2025. [doi:10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd](https://doi.org/10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd)

<a id="ref-OSMWC2026b"></a>OpenStreetMap Wiki contributors (2026). Overpass API/Overpass QL. [wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)

<a id="ref-OMF2026a"></a>Overture Maps Foundation (2026). Overture Maps Documentation. [docs.overturemaps.org](https://docs.overturemaps.org/)

<a id="ref-PP2023a"></a>Pesaresi, M. and Politis, P. (2023). GHS-BUILT-S R2023A - GHS built-up surface grid, derived from Sentinel2 composite and Landsat, multitemporal (1975-2030). [doi:10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA](https://doi.org/10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA)

<a id="ref-UNH2025a"></a>United Nations Human Settlements Programme (2025). SDG indicator metadata: Indicator 11.3.1, Ratio of land consumption rate to population growth rate. [unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Urban Growth](urban-growth.md) · [Land Use Efficiency](land-use-efficiency.md) · [Growth Simulation](growth-simulation.md) · [Land Use Mix](land-use-mix.md) · [Building Density](building-density.md) · [Decision Guide](decision-guide.md)
