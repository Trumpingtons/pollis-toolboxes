# Land Use Efficiency

## SDG Indicator 11.3.1

Indicator 11.3.1 of the Sustainable Development Goals is the ratio of the land consumption rate to the population growth rate, of which UN-Habitat is the custodian ([United Nations Human Settlements Programme (2025)](#ref-UNH2025a)). Its metadata defines the land consumption rate as the change of the built-up area over the built-up area of the earlier year, divided by the years between, and the population growth rate as the natural logarithm of the ratio of the populations, divided by the years between ([United Nations Human Settlements Programme (2025)](#ref-UNH2025a)). The tab Land Use Efficiency of Land Use and Spatial Planning gives both rates and their ratio for each period of the GHS Urban Centre Database 2025.

## The Global Human Settlement Layer as Its Baseline

Melchiorri and colleagues presented a global estimate of the land use efficiency indicator for about 10,000 urban centres between 1990 and 2015 from the Global Human Settlement Layer, and argued that its gridded, open, local yet globally consistent and multi-temporal data could fill the data gap for Sustainable Development Goal 11 ([Melchiorri et al. (2019)](#ref-MPFCK2019a)). The GHS Urban Centre Database 2025 gives the indicator for its urban centres in its theme SDG ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a)), which the tab Land Use Efficiency of Land Use and Spatial Planning reads with the function `ghsl_centres` of SmartRegions.jl.

## Reading the Ratio

When both rates are positive, a ratio of the land consumption rate to the population growth rate above 1 means the built-up area grew faster than the population, and below 1 that it grew more slowly. The metadata of SDG 11.3.1 notes the limitations of reading the ratio, among them zero or negative population growth ([United Nations Human Settlements Programme (2025)](#ref-UNH2025a)). The tab Land Use Efficiency of Land Use and Spatial Planning therefore says beside each ratio what the two rates say together: which grew faster, or that one of them fell.

## Ratios Beyond Five

When the population barely changes, the population growth rate is close to zero and the ratio becomes very large or very small. The CSV of the theme SDG of the GHS Urban Centre Database 2025 writes ratios beyond 5 and below −5 as the text >5 and <-5 rather than as numbers. The tab Land Use Efficiency of Land Use and Spatial Planning keeps that text, and the Next Step Values Beyond ±5 gives the two rates of those periods and how many centres of the Country have such ratios.

## Built-Up Area per Person

The metadata of SDG 11.3.1 gives secondary indicators beside the ratio, among them the built-up area per capita and the total change of the built-up area ([United Nations Human Settlements Programme (2025)](#ref-UNH2025a)). The Next Step Built-Up per Person of Land Use Efficiency computes them at each epoch from the theme GHSL of the GHS Urban Centre Database 2025.

## The Periods of the Database

The theme SDG of the GHS Urban Centre Database 2025 gives the rates for periods of five or ten years from 1975 to 2030 and for the longer periods 1975–2020, 1990–2020 and 2000–2020 ([Mari Rivero et al. (2024)](#ref-MMFSG...2024a)). The period 2020–2030 rests on the projected epochs of the Global Human Settlement Layer ([European Commission (2024)](#ref-EC2024a)). The Next Step Cities of the Country of Land Use Efficiency compares the centres of the Country over 2000–2020.

## References

<a id="ref-EC2024a"></a>European Commission (2024). *GHSL Data Package 2023*. Luxembourg: Publications Office of the European Union. [doi:10.2760/098587](https://doi.org/10.2760/098587)

<a id="ref-MMFSG...2024a"></a>Mari Rivero, I., Melchiorri, M., Florio, P., Schiavina, M., Goch, K., Politis, P., Uhl, J. H., Pesaresi, M., Maffenini, L., Sulis, P., Crippa, M., Guizzardi, D., Pisoni, E., Belis, C., Jacome Felix Oom, D., Branco, A., Mwaniki, D., Kochulem, E., Githira, D., Carioli, A., Ehrlich, D., Tommasi, P., Kemper, T. and Dijkstra, L. (2024). GHS-UCDB R2024A - GHS Urban Centre Database 2025. [doi:10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd](https://doi.org/10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd)

<a id="ref-MPFCK2019a"></a>Melchiorri, M., Pesaresi, M., Florczyk, A. J., Corbane, C. and Kemper, T. (2019). Principles and Applications of the Global Human Settlement Layer as Baseline for the Land Use Efficiency Indicator—SDG 11.3.1. *ISPRS International Journal of Geo-Information*, 8(2), 96. [doi:10.3390/ijgi8020096](https://doi.org/10.3390/ijgi8020096)

<a id="ref-UNH2025a"></a>United Nations Human Settlements Programme (2025). SDG indicator metadata: Indicator 11.3.1, Ratio of land consumption rate to population growth rate. [unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Urban Growth](urban-growth.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
