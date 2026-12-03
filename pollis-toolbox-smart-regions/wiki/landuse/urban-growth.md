# Urban Growth

## The GHS Urban Centre Database

The GHS Urban Centre Database 2025 (GHS-UCDB R2024A) of the European Commission's Joint Research Centre gives the urban centres of the world delineated in 2025, with attributes in thematic domains, among them the built-up surface, volume and population of each epoch from 1975 to 2030, as GeoPackage, CSV and spreadsheet, under the Creative Commons Attribution 4.0 licence ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a)). Its report describes the delineation of the centres and the thematic domains, indicators and attributes of the database, with their sources and methods ([Melchiorri et al. (2024)](#ref-MMFSK...2024a)). The tab Urban Growth of Land Use and Spatial Planning reads its theme GHSL with the function `ghsl_centres` of SmartRegions.jl.

## What an Urban Centre Is

In the GHS Urban Centre Database 2025, an urban centre is a cluster of grid cells with a density of at least 1,500 inhabitants per square kilometre and at least 50,000 inhabitants in all, delineated in 2025 ([Melchiorri et al. (2024)](#ref-MMFSK...2024a)). An urban centre is therefore not a municipality: its extent follows the density of the population, and may cover parts of several municipalities or only part of one.

## Growth Within the Extent of 2025

The values of every epoch from 1975 to 2030 in the GHS Urban Centre Database 2025 are given for the urban centres delineated in 2025 ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a)). The growth that the tab Urban Growth of Land Use and Spatial Planning shows is the growth within that extent: built-up land and population outside the extent of 2025 are not counted at any epoch.

## Built-Up Surface, Volume and Population

The Global Human Settlement Layer derives its built-up surface, residential and non-residential, from Landsat and a Sentinel-2 composite ([Pesaresi and Politis (2023)](#ref-PP2023a)), and its data package describes the grids of built-up surface, height and volume and of population, with their input data, methods and expected errors ([European Commission (2024)](#ref-EC2024a)). The tab Urban Growth of Land Use and Spatial Planning gives, for each epoch, the population, the built-up area in km², the residential share of it, and the built-up area and built volume a person, with the volume over the built-up area as a measure of how tall the centre is built.

## Observed, Interpolated and Projected Epochs

The GHSL Data Package 2023 distinguishes the epochs observed by satellite from those interpolated or extrapolated, among them the projections of 2025 and 2030 ([European Commission (2024)](#ref-EC2024a)). The tab Urban Growth of Land Use and Spatial Planning marks the epochs after 2020 as projected; changes between two interpolated epochs follow the interpolation, not a new observation.

## The Urban Centres of a Country

The GHS Urban Centre Database 2025 names each urban centre in English and gives its country ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a)). The Next Step Centres of the Country of Urban Growth lists the centres of the Country with their ids, population and built-up area in 2025, and Cities of the Country sets the largest side by side with their growth since 1975.

## References

<a id="ref-EC2024a"></a>European Commission (2024). *GHSL Data Package 2023*. Luxembourg: Publications Office of the European Union. [doi:10.2760/098587](https://doi.org/10.2760/098587)

<a id="ref-MMFSG...2024a"></a>Mari Rivero, I., Melchiorri, M., Florio, P., Schiavina, M., Goch, K., Politis, P., Uhl, J. H., Pesaresi, M., Maffenini, L., Sulis, P., Crippa, M., Guizzardi, D., Pisoni, E., Belis, C., Jacome Felix Oom, D., Branco, A., Mwaniki, D., Kochulem, E., Githira, D., Carioli, A., Ehrlich, D., Tommasi, P., Kemper, T. and Dijkstra, L. (2024). GHS-UCDB R2024A - GHS Urban Centre Database 2025. [doi:10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd](https://doi.org/10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd)

<a id="ref-MMFSK...2024a"></a>Melchiorri, M., Mari Rivero, I., Florio, P., Schiavina, M., Krasnodębska, K., Politis, P., Uhl, J. H., Pesaresi, M., Maffenini, L., Sulis, P., Crippa, M., Guizzardi, D., Pisoni, E., Belis, C., Oom, D., Branco, A., Mwaniki, D., Githira, D., Kochulem, E., Tommasi, P., Carioli, A., Ehrlich, D., Kemper, T. and Dijkstra, L. (2024). *Stats in the City – the GHSL Urban Centre Database 2025*. Luxembourg: Publications Office of the European Union. [doi:10.2760/3046391](https://doi.org/10.2760/3046391)

<a id="ref-PP2023a"></a>Pesaresi, M. and Politis, P. (2023). GHS-BUILT-S R2023A - GHS built-up surface grid, derived from Sentinel2 composite and Landsat, multitemporal (1975-2030). [doi:10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA](https://doi.org/10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Land Use Efficiency](land-use-efficiency.md) · [Growth Simulation](growth-simulation.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
