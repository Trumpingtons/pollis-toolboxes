# Rural Access Index

## A Transport Indicator of Rural Isolation

The Rural Access Index was established as one of the Transport Headline Indicators that the World Bank's Transport Sector Board endorsed in 2003, adopted for the Results Measurement System of the 14th round of the International Development Association, in view of the established links between physical isolation and poverty; it estimates the proportion of the rural population that has adequate access to the transport system ([Roberts, Shyam and Rastogi (2006)](#ref-RSR2006a)). The tab Rural Access Index of the panel Rural Accessibility and Connectivity computes it for an area with the functions `road_points`, `nearest_point`, `urban_clusters` and `share_within` of SmartRegions.jl.

## SDG Indicator 9.1.1

Indicator 9.1.1 of the Sustainable Development Goals, commonly known as the Rural Access Index, is the share of a country's rural population that lives within 2 km of an all-season road, and the World Bank is its custodian ([World Bank (2024)](#ref-WB2024b)). It is measured by combining three sets of geospatial data: where people live, the road network and road passability, and any norm of connectivity, such as the 2 km, is then applied in the same way in every country. The Distance of the tab Rural Access Index in Rural Accessibility and Connectivity is 2 km by default, and the Next Step Access at Other Distances gives the share within 1, 2, 3, 5 and 10 km.

## From Household Surveys to Spatial Data

The first estimates of the Rural Access Index, 68.3 percent of the rural population, came from household surveys, which are costly to repeat, inconsistent across countries and not spatially representative enough to guide operations; spatial data and new technologies make it possible to update the condition of the road network and the index more regularly ([World Bank (2016)](#ref-WB2016a)). Iimi et al. computed subnational Rural Access Indices by the new spatial method in eight countries and found road density and road condition to be important determinants of the index in the African ones, and the condition of roads particularly relevant in the South Asian ones ([Iimi et al. (2016)](#ref-IAADM...2016a)). The tab Rural Access Index of Rural Accessibility and Connectivity follows the spatial method, with a population grid and the roads of OpenStreetMap.

## The All-Season Road

An all-season road is motorable all year round by the prevailing means of rural transport, often a pick-up or a truck without four-wheel drive; predictable interruptions of short duration during heavy rain are accepted, but a road likely to be impassable for 7 days or more a year is not all-season, and all-season roads can be unpaved, unlike the all-weather roads of some road agencies ([World Bank (2024)](#ref-WB2024b)). Where government road data are not detailed enough, OpenStreetMap may be used. The function `road_points` of SmartRegions.jl takes as roads the classes of highway of `ALL_SEASON`, motorways to tertiary roads with their links, unclassified roads, residential and living streets, without those whose tag `surface` is dirt, earth, ground, mud, sand or grass (`SEASONAL_SURFACES`), and puts a point every 50 m along them. Tracks and paths are left out. The Next Step A Stricter All-Season Rule of the tab Rural Access Index in Rural Accessibility and Connectivity leaves out the roads tagged unpaved, gravel, fine gravel, compacted, pebblestone or rock as well.

## Where People Live: the GHSL's Population Grid

GHS-POP R2023A gives the residents of each cell of 100 m in World Mollweide from 1975 to 2020 every five years, with projections to 2025 and 2030, disaggregated from the census or administrative units of GPWv4.11 to the cells by the distribution, density and classification of the built-up surface of the Global Human Settlement Layer ([Schiavina, Freire and MacManus (2023)](#ref-SFM2023a); [European Commission (2024)](#ref-EC2024a)). The function `ghsl_square` of SmartRegions.jl reads the cells whose centre lies within a square on the ground around a place, and `nearest_point` gives the metres from the centre of each cell to the nearest point of a road. The tab Rural Access Index of Rural Accessibility and Connectivity reads the epoch of Residents of, 2020 or 2025.

## Rural Residents: Outside the Urban Clusters

The Rural Access Index needs a consistent definition of urban and rural areas, so that urban areas are excluded, since including them would bias the index upward ([World Bank (2024)](#ref-WB2024b)). The Degree of Urbanisation, endorsed by the United Nations Statistical Commission in March 2020, classifies the cells of 1 km of a population grid into urban centres, urban clusters and rural grid cells ([Eurostat (2021)](#ref-Eur2021a)); an urban cluster is a group of contiguous cells, diagonals included, with at least 300 inhabitants a km² each and 5,000 inhabitants together ([Dijkstra et al. (2021)](#ref-DFFKM...2021a)). The function `urban_clusters` of SmartRegions.jl finds the cells of 1 km of the GHSL grid that make urban clusters within the square, and the tab Rural Access Index of Rural Accessibility and Connectivity counts as rural the residents of the other cells of 100 m.

## References

<a id="ref-DFFKM...2021a"></a>Dijkstra, L., Florczyk, A. J., Freire, S., Kemper, T., Melchiorri, M., Pesaresi, M. and Schiavina, M. (2021). Applying the Degree of Urbanisation to the Globe: A New Harmonised Definition Reveals a Different Picture of Global Urbanisation. *Journal of Urban Economics*, 125, 103312. [doi:10.1016/j.jue.2020.103312](https://doi.org/10.1016/j.jue.2020.103312)

<a id="ref-EC2024a"></a>European Commission (2024). *GHSL Data Package 2023*. Luxembourg: Publications Office of the European Union. [doi:10.2760/098587](https://doi.org/10.2760/098587)

<a id="ref-Eur2021a"></a>Eurostat (2021). *Applying the Degree of Urbanisation: A Methodological Manual to Define Cities, Towns and Rural Areas for International Comparisons, 2021 Edition*. Luxembourg: Publications Office of the European Union. [doi:10.2785/706535](https://doi.org/10.2785/706535)

<a id="ref-IAADM...2016a"></a>Iimi, A., Ahmed, F., Anderson, E. C., Diehl, A. S., Maiyo, L., Peralta-Quirós, T. and Rao, K. S. (2016). *New Rural Access Index: Main Determinants and Correlation to Poverty*. Policy Research Working Paper 7876. Washington, DC: World Bank. [doi:10.1596/1813-9450-7876](https://doi.org/10.1596/1813-9450-7876)

<a id="ref-RSR2006a"></a>Roberts, P., Shyam, K. C. and Rastogi, C. (2006). *Rural Access Index: A Key Development Indicator*. Transport Papers TP-10. Washington, DC: World Bank. [documents.worldbank.org/curated/en/721501468330324068](http://documents.worldbank.org/curated/en/721501468330324068)

<a id="ref-SFM2023a"></a>Schiavina, M., Freire, S. and MacManus, K. (2023). GHS-POP R2023A - GHS population grid multitemporal (1975-2030). [doi:10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe](https://doi.org/10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe)

<a id="ref-WB2016a"></a>World Bank (2016). *Measuring Rural Access: Using New Technologies*. Washington, DC: World Bank. [documents.worldbank.org/curated/en/367391472117815229](http://documents.worldbank.org/curated/en/367391472117815229)

<a id="ref-WB2024b"></a>World Bank (2024). SDG indicator metadata: Indicator 9.1.1, Proportion of the rural population who live within 2 km of an all-season road. [unstats.un.org/sdgs/metadata/files/Metadata-09-01-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-09-01-01.pdf)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Travel Time to Services](travel-time.md) · [Public Transport Access](public-transport-access.md)
