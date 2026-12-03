# Land Use and Spatial Planning — Factsheet

**Land Use and Spatial Planning** computes, from open data that needs no account, five views of how a city uses its land: the growth of an urban centre of the GHS Urban Centre Database 2025 from 1975 to 2030 ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a)); its land use efficiency, SDG indicator 11.3.1 ([United Nations Human Settlements Programme (2025)](#ref-UNH2025a)); a cellular automaton of urban growth calibrated on the 100 m grids of built-up surface of the Global Human Settlement Layer ([Pesaresi and Politis (2023)](#ref-PP2023a)) and checked by the figure of merit ([Pontius et al. (2008)](#ref-PBCCD...2008a)); the entropy of the mix of land uses of OpenStreetMap ([Cervero and Kockelman (1997)](#ref-CK1997a)); and the Spacematrix measures of density of the buildings of Overture Maps ([Berghauser Pont and Haupt (2010)](#ref-BH2010a)).

| Item | Land Use and Spatial Planning panel |
|---|---|
| **Purpose** | How an urban centre grew, whether its built-up area grew faster than its population, which land a model of growth would build next, how mixed the land uses of a district are, and how dense its buildings |
| **Input** | A City and its Country; a place by Longitude and Latitude; for Growth Simulation a Radius, three epochs, the Built From level and the Neighbourhood; for Land Use Mix a Distance and a Cell; for Building Density a Distance, a Cell and a Storey Height |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`ghsl_centres`, `ghsl_grid`, `mollweide`, `neighbour_share`, `growth_model`, `grow_built`, `figure_of_merit`, `land_use_mix`, `spacematrix`, `osm_overpass`, `osm_read`, `overture`, `utmzone`, `columns_table`), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl), [ArchGDAL.jl](https://github.com/yeesian/ArchGDAL.jl) |
| **Tabs** | Urban Growth; Land Use Efficiency; Growth Simulation; Land Use Mix; Building Density |
| **Account** | None |
| **Examples** | Vienna, Austria, in every tab: the urban centre Vienna, and the place 16.3725, 48.2083 |

## What Each Tab of Land Use and Spatial Planning Computes

| Tab | Data | Computation | Table |
|---|---|---|---|
| Urban Growth | The theme GHSL of the GHS Urban Centre Database 2025: the built-up surface, volume and population of every urban centre at each epoch from 1975 to 2030 | The population, built-up area, residential share, built-up area a person and volume a person of the centre at each epoch | `centres`, `growth` |
| Land Use Efficiency | The theme SDG of the same database: the land consumption rate, population growth rate and their ratio of each period | The two rates and their ratio for each period, and what they say together | `sdg`, `efficiency` |
| Growth Simulation | The 100 m grids of built-up surface of the Global Human Settlement Layer at three epochs | A logistic regression of the cells built between the first two epochs on their built neighbours and their distance from the place, a cellular automaton run from the second epoch to the third, and its figure of merit | none: the matrices `built` and `simulated` |
| Land Use Mix | The land use of OpenStreetMap around the place, from the Overpass API | The area of residential, commercial, retail and industrial land in each cell of a grid, and the entropy index of their mix | `landuse`, `areas`, `cells`, `cell_uses`, `mix` |
| Building Density | The buildings of Overture Maps around the place, with their heights and numbers of floors | The footprint and floor area in each cell of a grid, and the floor space index, ground space index, storeys and open space ratio | `buildings`, `footprints`, `plots`, `plot_floors`, `density` |

## Files Kept in the Folder of Land Use and Spatial Planning

The panel keeps its downloads in the folder landuse of the Folder. The CSV of each theme of the GHS Urban Centre Database is downloaded once, as a zip that is removed once the CSV is out of it; each tile of 1,000 km of a grid of the Global Human Settlement Layer is downloaded once for each epoch, and kept as a GeoTIFF; the land use of OpenStreetMap is kept as a file for each place and Distance. The buildings of Overture Maps are read when the tab runs, and not kept. The Export Next Steps write their CSV files in the same folder.

## What the Next Steps of Land Use and Spatial Planning Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Growth Through the Epochs, Rates by Period, Agreement Map, Mix Map, Density Map | The population, built-up area and volume as indexes; the two rates of each period; the hits, misses and false alarms of the simulation on a map; the entropy of each cell; the floor space index of each cell |
| Diagnose | Centres of the Country, Values Beyond ±5, Grid Check, Land Uses Read, Heights Check | The urban centres to choose; the ratios the database writes as >5 or <-5; the built cells of each epoch and those near the Built From level; every land use read, and the overlap of their polygons; where the floors of the buildings come from |
| Predict | Growth Ahead | The automaton refitted on the later two epochs and run on ten years |
| Compare | Cities of the Country (Urban Growth), Cities of the Country (Land Use Efficiency), Neighbourhoods, Mix by Distance, Storey Heights | The largest centres of the country; the rates of every centre of the country; the figure of merit with three neighbourhoods; the mix in rings of 500 m; the floor space index with four storey heights |
| Interpret | Volume and Height, Built-Up per Person, Conversion Probabilities, Most Mixed Cells, Spacematrix | The volume a person and the mean height of the buildings; the secondary indicators of SDG 11.3.1; the probabilities of the calibrated model; the ten cells of highest entropy; the cells on the Spacematrix diagram |
| Export | Save Growth as CSV, Save Efficiency as CSV, Save Simulation as CSV, Save Mix as CSV, Save Density as CSV | The tables of the tab, as files |

## References

<a id="ref-BH2010a"></a>Berghauser Pont, M. and Haupt, P. (2010). *Spacematrix: Space, Density and Urban Form*. Rotterdam: NAi Publishers.

<a id="ref-CK1997a"></a>Cervero, R. and Kockelman, K. (1997). Travel demand and the 3Ds: Density, diversity, and design. *Transportation Research Part D: Transport and Environment*, 2(3), 199–219. [doi:10.1016/S1361-9209(97)00009-6](https://doi.org/10.1016/S1361-9209(97)00009-6)

<a id="ref-MMFSG...2024a"></a>Mari Rivero, I., Melchiorri, M., Florio, P., Schiavina, M., Goch, K., Politis, P., Uhl, J. H., Pesaresi, M., Maffenini, L., Sulis, P., Crippa, M., Guizzardi, D., Pisoni, E., Belis, C., Jacome Felix Oom, D., Branco, A., Mwaniki, D., Kochulem, E., Githira, D., Carioli, A., Ehrlich, D., Tommasi, P., Kemper, T. and Dijkstra, L. (2024). GHS-UCDB R2024A - GHS Urban Centre Database 2025. [doi:10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd](https://doi.org/10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd)

<a id="ref-PP2023a"></a>Pesaresi, M. and Politis, P. (2023). GHS-BUILT-S R2023A - GHS built-up surface grid, derived from Sentinel2 composite and Landsat, multitemporal (1975-2030). [doi:10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA](https://doi.org/10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA)

<a id="ref-PBCCD...2008a"></a>Pontius, R. G., Boersma, W., Castella, J.-C., Clarke, K., de Nijs, T., Dietzel, C., Duan, Z., Fotsing, E., Goldstein, N., Kok, K., Koomen, E., Lippitt, C. D., McConnell, W., Mohd Sood, A., Pijanowski, B., Pithadia, S., Sweeney, S., Trung, T. N., Veldkamp, A. T. and Verburg, P. H. (2008). Comparing the input, output, and validation maps for several models of land change. *The Annals of Regional Science*, 42(1), 11–37. [doi:10.1007/s00168-007-0138-2](https://doi.org/10.1007/s00168-007-0138-2)

<a id="ref-UNH2025a"></a>United Nations Human Settlements Programme (2025). SDG indicator metadata: Indicator 11.3.1, Ratio of land consumption rate to population growth rate. [unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf)

## See Also
- [Overview](overview.md) · [Urban Growth](urban-growth.md) · [Land Use Efficiency](land-use-efficiency.md) · [Growth Simulation](growth-simulation.md) · [Land Use Mix](land-use-mix.md) · [Building Density](building-density.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
