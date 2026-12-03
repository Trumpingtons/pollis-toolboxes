# Land Use and Spatial Planning — Overview

## Land Use in Spatial Planning

Spatial planning decides where a city grows, how its land is used and how densely it is built. The panel Land Use and Spatial Planning measures each of these from open data: the growth of an urban centre's built-up area and population through the decades, whether its land was used efficiently as the Sustainable Development Goals measure it, which land a cellular automaton calibrated on past growth would build next, how mixed the land uses of a district are, and how dense its buildings stand.

## The Global Human Settlement Layer

The Global Human Settlement Layer of the European Commission's Joint Research Centre describes the human presence on the planet from two quantitative factors, the spatial distribution of built-up structures and that of resident people, observed in the long-term temporal domain from archives of satellite imagery, census data and volunteered geographic information ([Melchiorri et al. (2019)](#ref-MPFCK2019a)). Its grid of built-up surface gives the square metres built in each cell for the epochs from 1975 to 2030 in steps of five years, at 100 m in World Mollweide, derived from Landsat and a Sentinel-2 composite ([Pesaresi and Politis (2023)](#ref-PP2023a)). The tabs Urban Growth, Land Use Efficiency and Growth Simulation of Land Use and Spatial Planning read it.

## Urban Centres and Their Growth

The GHS Urban Centre Database 2025 gives the urban centres of the world delineated in 2025, with the built-up surface, volume and population of each epoch from 1975 to 2030 and the land use efficiency of SDG 11.3.1 ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a)). An urban centre is a cluster of grid cells with a density of at least 1,500 inhabitants per square kilometre and at least 50,000 inhabitants ([Melchiorri et al. (2024)](#ref-MMFSK...2024a)). The tab Urban Growth of Land Use and Spatial Planning gives a centre's population, built-up area and volume at each epoch; the wiki Urban Growth describes the data.

## Land Use Efficiency

SDG indicator 11.3.1 is the ratio of the land consumption rate to the population growth rate, of which UN-Habitat is the custodian ([United Nations Human Settlements Programme (2025)](#ref-UNH2025a)). Melchiorri and colleagues estimated it from the Global Human Settlement Layer for about 10,000 urban centres between 1990 and 2015 ([Melchiorri et al. (2019)](#ref-MPFCK2019a)). The tab Land Use Efficiency of Land Use and Spatial Planning gives the two rates and their ratio for each period of the GHS Urban Centre Database; the wiki Land Use Efficiency describes how to read them.

## Simulating Urban Growth

White and Engelen developed a cellular automaton to model the spatial structure of urban land use over time ([White and Engelen (1993)](#ref-WE1993a)); Clarke, Hoppen and Gaydos calibrated one on historical maps of the San Francisco Bay area ([Clarke, Hoppen and Gaydos (1997)](#ref-CHG1997a)); and Wu derived the initial probability of conversion from observed sequential land use data, updated by the strength of neighbourhood development ([Wu (2002)](#ref-Wu2002a)). The tab Growth Simulation of Land Use and Spatial Planning calibrates a cellular automaton on two epochs of the Global Human Settlement Layer and checks it on a third by the figure of merit of Pontius and colleagues ([Pontius et al. (2008)](#ref-PBCCD...2008a)); the wiki Growth Simulation describes how.

## The Mix of Land Uses

Cervero and Kockelman related three dimensions of the built environment, density, diversity of land uses and design, to travel demand, with an entropy index among their measures of land-use diversity ([Cervero and Kockelman (1997)](#ref-CK1997a)); Song, Merlin and Rodriguez compared the measures of land use mix ([Song, Merlin and Rodriguez (2013)](#ref-SMR2013a)). The tab Land Use Mix of Land Use and Spatial Planning computes the entropy index in each cell of a grid from the land use of OpenStreetMap; the wiki Land Use Mix describes how.

## The Density of Buildings

Berghauser Pont and Haupt related density and urban form through four measures of an area, the floor space index, the ground space index, the open space ratio and the mean number of storeys, and the Spacematrix, a diagram that relates them ([Berghauser Pont and Haupt (2010)](#ref-BH2010a)). The tab Building Density of Land Use and Spatial Planning computes them in each cell of a grid from the buildings of Overture Maps; the wiki Building Density describes how.

## The Data of Land Use and Spatial Planning

Every source of Land Use and Spatial Planning is open and needs no account. The GHS Urban Centre Database and the grids of built-up surface are published by the Joint Research Centre under the Creative Commons Attribution 4.0 licence ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a); [Pesaresi and Politis (2023)](#ref-PP2023a)); the land use comes from OpenStreetMap through the Overpass API ([Haklay and Weber (2008)](#ref-HW2008a); [OpenStreetMap Wiki contributors (2026)](#ref-OSMWC2026b)); and the buildings from the GeoParquet files of Overture Maps ([Overture Maps Foundation (2026)](#ref-OMF2026a)). The panel reads them into DuckDB with DuckDB.jl and Tables.jl, reads the grids with ArchGDAL.jl, and draws its charts with ECharts.jl ([Raasveldt and Mühleisen (2026)](#ref-RM2026a); [Quinn (2023)](#ref-Qui2023c); [Ng (2026)](#ref-Ng2026a); [Zwitch (2026)](#ref-Zwi2026a)).

## References

<a id="ref-BH2010a"></a>Berghauser Pont, M. and Haupt, P. (2010). *Spacematrix: Space, Density and Urban Form*. Rotterdam: NAi Publishers.

<a id="ref-CK1997a"></a>Cervero, R. and Kockelman, K. (1997). Travel demand and the 3Ds: Density, diversity, and design. *Transportation Research Part D: Transport and Environment*, 2(3), 199–219. [doi:10.1016/S1361-9209(97)00009-6](https://doi.org/10.1016/S1361-9209(97)00009-6)

<a id="ref-CHG1997a"></a>Clarke, K. C., Hoppen, S. and Gaydos, L. (1997). A Self-Modifying Cellular Automaton Model of Historical Urbanization in the San Francisco Bay Area. *Environment and Planning B: Planning and Design*, 24(2), 247–261. [doi:10.1068/b240247](https://doi.org/10.1068/b240247)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-MMFSG...2024a"></a>Mari Rivero, I., Melchiorri, M., Florio, P., Schiavina, M., Goch, K., Politis, P., Uhl, J. H., Pesaresi, M., Maffenini, L., Sulis, P., Crippa, M., Guizzardi, D., Pisoni, E., Belis, C., Jacome Felix Oom, D., Branco, A., Mwaniki, D., Kochulem, E., Githira, D., Carioli, A., Ehrlich, D., Tommasi, P., Kemper, T. and Dijkstra, L. (2024). GHS-UCDB R2024A - GHS Urban Centre Database 2025. [doi:10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd](https://doi.org/10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd)

<a id="ref-MMFSK...2024a"></a>Melchiorri, M., Mari Rivero, I., Florio, P., Schiavina, M., Krasnodębska, K., Politis, P., Uhl, J. H., Pesaresi, M., Maffenini, L., Sulis, P., Crippa, M., Guizzardi, D., Pisoni, E., Belis, C., Oom, D., Branco, A., Mwaniki, D., Githira, D., Kochulem, E., Tommasi, P., Carioli, A., Ehrlich, D., Kemper, T. and Dijkstra, L. (2024). *Stats in the City – the GHSL Urban Centre Database 2025*. Luxembourg: Publications Office of the European Union. [doi:10.2760/3046391](https://doi.org/10.2760/3046391)

<a id="ref-MPFCK2019a"></a>Melchiorri, M., Pesaresi, M., Florczyk, A. J., Corbane, C. and Kemper, T. (2019). Principles and Applications of the Global Human Settlement Layer as Baseline for the Land Use Efficiency Indicator—SDG 11.3.1. *ISPRS International Journal of Geo-Information*, 8(2), 96. [doi:10.3390/ijgi8020096](https://doi.org/10.3390/ijgi8020096)

<a id="ref-Ng2026a"></a>Ng, Y. (2026). ArchGDAL.jl: A high level API for GDAL, the Geospatial Data Abstraction Library. [github.com/yeesian/ArchGDAL.jl](https://github.com/yeesian/ArchGDAL.jl)

<a id="ref-OSMWC2026b"></a>OpenStreetMap Wiki contributors (2026). Overpass API/Overpass QL. [wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)

<a id="ref-OMF2026a"></a>Overture Maps Foundation (2026). Overture Maps Documentation. [docs.overturemaps.org](https://docs.overturemaps.org/)

<a id="ref-PP2023a"></a>Pesaresi, M. and Politis, P. (2023). GHS-BUILT-S R2023A - GHS built-up surface grid, derived from Sentinel2 composite and Landsat, multitemporal (1975-2030). [doi:10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA](https://doi.org/10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA)

<a id="ref-PBCCD...2008a"></a>Pontius, R. G., Boersma, W., Castella, J.-C., Clarke, K., de Nijs, T., Dietzel, C., Duan, Z., Fotsing, E., Goldstein, N., Kok, K., Koomen, E., Lippitt, C. D., McConnell, W., Mohd Sood, A., Pijanowski, B., Pithadia, S., Sweeney, S., Trung, T. N., Veldkamp, A. T. and Verburg, P. H. (2008). Comparing the input, output, and validation maps for several models of land change. *The Annals of Regional Science*, 42(1), 11–37. [doi:10.1007/s00168-007-0138-2](https://doi.org/10.1007/s00168-007-0138-2)

<a id="ref-Qui2023c"></a>Quinn, J. (2023). Tables.jl: An interface for tables in Julia. [github.com/JuliaData/Tables.jl](https://github.com/JuliaData/Tables.jl)

<a id="ref-RM2026a"></a>Raasveldt, M. and Mühleisen, H. (2026). DuckDB.jl: The DuckDB Julia package. [github.com/duckdb/DuckDB.jl](https://github.com/duckdb/DuckDB.jl)

<a id="ref-SMR2013a"></a>Song, Y., Merlin, L. and Rodriguez, D. (2013). Comparing measures of urban land use mix. *Computers, Environment and Urban Systems*, 42, 1–13. [doi:10.1016/j.compenvurbsys.2013.08.001](https://doi.org/10.1016/j.compenvurbsys.2013.08.001)

<a id="ref-UNH2025a"></a>United Nations Human Settlements Programme (2025). SDG indicator metadata: Indicator 11.3.1, Ratio of land consumption rate to population growth rate. [unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf)

<a id="ref-WE1993a"></a>White, R. and Engelen, G. (1993). Cellular Automata and Fractal Urban Form: A Cellular Modelling Approach to the Evolution of Urban Land-Use Patterns. *Environment and Planning A: Economy and Space*, 25(8), 1175–1199. [doi:10.1068/a251175](https://doi.org/10.1068/a251175)

<a id="ref-Wu2002a"></a>Wu, F. (2002). Calibration of stochastic cellular automata: the application to rural-urban land conversions. *International Journal of Geographical Information Science*, 16(8), 795–818. [doi:10.1080/13658810210157769](https://doi.org/10.1080/13658810210157769)

<a id="ref-Zwi2026a"></a>Zwitch, R. (2026). ECharts.jl: Julia Package for the Apache ECharts v6 Visualization Library. [github.com/randyzwitch/ECharts.jl](https://github.com/randyzwitch/ECharts.jl)

## See Also
- [Factsheet](factsheet.md) · [Urban Growth](urban-growth.md) · [Land Use Efficiency](land-use-efficiency.md) · [Growth Simulation](growth-simulation.md) · [Land Use Mix](land-use-mix.md) · [Building Density](building-density.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
