# Land Use and Spatial Planning — Decision Guide

## Which Tab of Land Use and Spatial Planning to Use

| Question | Tab | Data |
|---|---|---|
| How did an urban centre's population, built-up area and volume change from 1975, and how are they projected to 2030? | Urban Growth | The theme GHSL of the GHS Urban Centre Database 2025 ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a)) |
| Did its built-up area grow faster or more slowly than its population, as SDG 11.3.1 measures it? | Land Use Efficiency | The theme SDG of the same database ([United Nations Human Settlements Programme (2025)](#ref-UNH2025a)) |
| Which land around a place would a model calibrated on past growth build next, and how well does it predict a later epoch? | Growth Simulation | The 100 m grids of built-up surface of the Global Human Settlement Layer ([Pesaresi and Politis (2023)](#ref-PP2023a)) |
| How mixed are the residential, commercial, retail and industrial land uses of a part of a city? | Land Use Mix | The land use of OpenStreetMap ([Haklay and Weber (2008)](#ref-HW2008a)) |
| How dense and how tall is a part of a city built? | Building Density | The buildings of Overture Maps ([Overture Maps Foundation (2026)](#ref-OMF2026a)) |

## Choosing the City and Country of Urban Growth and Land Use Efficiency

The City is the name of an urban centre of the GHS Urban Centre Database 2025 as the database writes it, in English, and the Country its country, also in English ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a)). An urban centre is delineated by the density of its population, at least 1,500 inhabitants per square kilometre and at least 50,000 in all ([Melchiorri et al. (2024)](#ref-MMFSK...2024a)), so towns below that size are not in the database. The Next Step Centres of the Country of Urban Growth lists the centres to choose from.

## Choosing the Place of Growth Simulation, Land Use Mix and Building Density

The Longitude and Latitude set the centre of the grid of Growth Simulation, Land Use Mix and Building Density of Land Use and Spatial Planning. For Growth Simulation a place at the centre of a city puts its built core in the middle of the square, with the growth at its edges; the Radius, in km, sets the half side of the square, and a larger square takes longer and may cross more tiles of 1,000 km. For Land Use Mix and Building Density the place is the centre of the district measured.

## Choosing the Epochs of Growth Simulation

The From and To Epochs of Growth Simulation calibrate the automaton, and the Check Epoch validates it. The GHSL Data Package 2023 distinguishes the epochs observed by satellite from those interpolated ([European Commission (2024)](#ref-EC2024a)): epochs near the observations give calibration and validation on observed change rather than on the interpolation. The three epochs must follow each other.

## Choosing the Built From Level and the Neighbourhood of Growth Simulation

Built From sets the share of a cell of 100 m covered by built-up surface from which the cell counts as built: 10% counts scattered buildings as built land, 50% only dense fabric. The Neighbourhood sets the square of cells around each cell from which its share of built neighbours is computed: 3 × 3, 5 × 5 or 7 × 7 cells. The Next Step Neighbourhoods compares the figure of merit of the three ([Pontius et al. (2008)](#ref-PBCCD...2008a)).

## Choosing the Distance and Cell of Land Use Mix

The Distance of Land Use Mix sets the half side of the square read around the place, and the Cell the side of each cell of its grid. The entropy index depends on the size of the area it is computed over ([Song, Merlin and Rodriguez (2013)](#ref-SMR2013a)): small cells fall more often within a single polygon of land use and have an entropy of 0, large cells mix more uses.

## Choosing the Distance, Cell and Storey Height of Building Density

The Distance of Building Density sets the radius of the circle of buildings read, and the Cell the side of each plan area of its grid. The measures of the Spacematrix apply to areas at the scales of the lot, the island, the fabric and the district ([Berghauser Pont and Haupt (2010)](#ref-BH2010a)): a cell of 100 m is close to a block, a larger cell to a fabric. The Storey Height sets the floors of the buildings with a height and no number of floors; the Next Step Storey Heights shows how much the floor space index depends on it.

## References

<a id="ref-BH2010a"></a>Berghauser Pont, M. and Haupt, P. (2010). *Spacematrix: Space, Density and Urban Form*. Rotterdam: NAi Publishers.

<a id="ref-EC2024a"></a>European Commission (2024). *GHSL Data Package 2023*. Luxembourg: Publications Office of the European Union. [doi:10.2760/098587](https://doi.org/10.2760/098587)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-MMFSG...2024a"></a>Mari Rivero, I., Melchiorri, M., Florio, P., Schiavina, M., Goch, K., Politis, P., Uhl, J. H., Pesaresi, M., Maffenini, L., Sulis, P., Crippa, M., Guizzardi, D., Pisoni, E., Belis, C., Jacome Felix Oom, D., Branco, A., Mwaniki, D., Kochulem, E., Githira, D., Carioli, A., Ehrlich, D., Tommasi, P., Kemper, T. and Dijkstra, L. (2024). GHS-UCDB R2024A - GHS Urban Centre Database 2025. [doi:10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd](https://doi.org/10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd)

<a id="ref-MMFSK...2024a"></a>Melchiorri, M., Mari Rivero, I., Florio, P., Schiavina, M., Krasnodębska, K., Politis, P., Uhl, J. H., Pesaresi, M., Maffenini, L., Sulis, P., Crippa, M., Guizzardi, D., Pisoni, E., Belis, C., Oom, D., Branco, A., Mwaniki, D., Githira, D., Kochulem, E., Tommasi, P., Carioli, A., Ehrlich, D., Kemper, T. and Dijkstra, L. (2024). *Stats in the City – the GHSL Urban Centre Database 2025*. Luxembourg: Publications Office of the European Union. [doi:10.2760/3046391](https://doi.org/10.2760/3046391)

<a id="ref-OMF2026a"></a>Overture Maps Foundation (2026). Overture Maps Documentation. [docs.overturemaps.org](https://docs.overturemaps.org/)

<a id="ref-PP2023a"></a>Pesaresi, M. and Politis, P. (2023). GHS-BUILT-S R2023A - GHS built-up surface grid, derived from Sentinel2 composite and Landsat, multitemporal (1975-2030). [doi:10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA](https://doi.org/10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA)

<a id="ref-PBCCD...2008a"></a>Pontius, R. G., Boersma, W., Castella, J.-C., Clarke, K., de Nijs, T., Dietzel, C., Duan, Z., Fotsing, E., Goldstein, N., Kok, K., Koomen, E., Lippitt, C. D., McConnell, W., Mohd Sood, A., Pijanowski, B., Pithadia, S., Sweeney, S., Trung, T. N., Veldkamp, A. T. and Verburg, P. H. (2008). Comparing the input, output, and validation maps for several models of land change. *The Annals of Regional Science*, 42(1), 11–37. [doi:10.1007/s00168-007-0138-2](https://doi.org/10.1007/s00168-007-0138-2)

<a id="ref-SMR2013a"></a>Song, Y., Merlin, L. and Rodriguez, D. (2013). Comparing measures of urban land use mix. *Computers, Environment and Urban Systems*, 42, 1–13. [doi:10.1016/j.compenvurbsys.2013.08.001](https://doi.org/10.1016/j.compenvurbsys.2013.08.001)

<a id="ref-UNH2025a"></a>United Nations Human Settlements Programme (2025). SDG indicator metadata: Indicator 11.3.1, Ratio of land consumption rate to population growth rate. [unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Urban Growth](urban-growth.md) · [Land Use Efficiency](land-use-efficiency.md) · [Growth Simulation](growth-simulation.md) · [Land Use Mix](land-use-mix.md) · [Building Density](building-density.md) · [Diagnostics](diagnostics.md)
