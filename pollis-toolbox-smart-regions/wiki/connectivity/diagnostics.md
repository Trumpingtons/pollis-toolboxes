# Rural Accessibility and Connectivity — Diagnostics

## Residents Modelled From Census Units

GHS-POP R2023A does not count people in each cell: it disaggregates the population of census or administrative units to cells of 100 m by the built-up surface mapped in each cell, and its 2025 and 2030 are projections ([Schiavina, Freire and MacManus (2023)](#ref-SFM2023a)). Where the census units are large, as in many rural areas, the residents of a cell follow the buildings the satellite saw rather than a count. The tabs Rural Access Index, Travel Time to Services, Public Transport and Measured Speeds of Rural Accessibility and Connectivity read the epoch of Residents of, 2020 or 2025, and their shares of residents carry this uncertainty.

## Urban Clusters Found Within the Square

The Degree of Urbanisation finds urban clusters on a population grid of 1 km covering a whole country ([Eurostat (2021)](#ref-Eur2021a)). The function `urban_clusters` of SmartRegions.jl, which the tabs Rural Access Index, Travel Time to Services, Public Transport and Measured Speeds of Rural Accessibility and Connectivity use, finds them within the square read only: a town cut by the edge of the square counts only its residents inside, and may fall below the 5,000 residents of an urban cluster ([Dijkstra et al. (2021)](#ref-DFFKM...2021a)), and a cell of 1 km that the square cuts counts its density over the part inside. A Radius that holds the whole town avoids it.

## The Square on the Ground and World Mollweide

The grids of the Global Human Settlement Layer are in World Mollweide ([European Commission (2024)](#ref-EC2024a)), whose grid is sheared far from the meridian of Greenwich, so a square of the grid there is not a square on the ground. The function `ghsl_square` of SmartRegions.jl reads a window of the grid wide enough to hold the square on the ground of the Radius, and keeps the cells whose centre lies inside it. The tabs of Rural Accessibility and Connectivity that count residents read their squares through it, so a place in New Zealand or Colorado has the same square on the ground as one near Greenwich.

## Roads and Surfaces in OpenStreetMap

Haklay compared OpenStreetMap with the Ordnance Survey in England and found its positions fairly accurate, on average within about 6 m, but its coverage incomplete after four years, many of its lines digitised without a complete set of attributes ([Haklay (2010)](#ref-Hak2010a)). An all-season road is defined by its passability through the year ([World Bank (2024)](#ref-WB2024b)), which OpenStreetMap does not record; the tab Rural Access Index of Rural Accessibility and Connectivity takes the class of the highway and its tag surface, which many roads lack. The Next Step Roads and Their Surfaces gives the km of each class and the share whose surface is tagged, and A Stricter All-Season Rule the index without the roads tagged unpaved or gravel.

## Distances in a Straight Line

The Rural Access Index measures the distance from where people live to a road ([World Bank (2024)](#ref-WB2024b)), and SDG indicator 11.2.1 the walking distance along the street network to a stop ([United Nations Human Settlements Programme (2025)](#ref-UNH2025b)). The function `nearest_point` of SmartRegions.jl measures the distance from the centre of each cell of 100 m in a straight line, on a plane tangent to the Earth at the centre of the area. The tabs Rural Access Index and Public Transport of Rural Accessibility and Connectivity therefore count a resident across a river or a ravine from a road or stop as near it, and their shares can be higher than along the paths people walk.

## Travel Times at the Speed Limit

The function `street_network` of SmartRegions.jl times each road at its speed limit, or else at a speed for its class, without traffic, junctions or the time to reach a car. The tab Travel Time to Services of Rural Accessibility and Connectivity gives each cell of residents the minutes of the node of the road network nearest its centre, and leaves beyond reach the residents of cells more than 5 km from it; the Next Step Distance to the Network gives the residents by their distance to the network. Weiss et al. map travel times by motorised transport and on foot ([Weiss et al. (2020)](#ref-WNVGB...2020a)); the tab gives the times by car only.

## Services Missing From OpenStreetMap

Weiss et al. found no comprehensive database of healthcare facilities, and compiled theirs from OpenStreetMap, Google Maps and academic sources ([Weiss et al. (2020)](#ref-WNVGB...2020a)). The tab Travel Time to Services of Rural Accessibility and Connectivity reads OpenStreetMap only: a doctor, pharmacy, school or supermarket not mapped there is not found, and the next one farther away is taken. A hospital counts as a doctor. The Next Step Services Found lists each service read, which can be checked against what is known of the area.

## The Day of a GTFS Timetable

A GTFS timetable gives the days on which each service runs by its calendars and calendar dates ([MobilityData (2026)](#ref-Mob2026a)). The tab Public Transport of Rural Accessibility and Connectivity counts the departures of the first Tuesday, Wednesday or Thursday from today on which the timetable runs, so a resort's winter and summer timetables give different answers; the Next Step Trips Day by Day shows the trips of every day it covers, and Stops Without Service the stops with no departure on the day.

## Eligibility Declared by Operators

The statistics of Ma connexion internet count the premises eligible to each technology and rate of fixed access, not the premises connected nor the rates delivered ([Arcep (2026a)](#ref-Arc2026a)). The statistics start in the third quarter of 2020, and some premises have no information; the Next Step Premises and Unknowns of the tab Fixed Broadband in Rural Accessibility and Connectivity gives the premises counted and those not eligible to 0.512 Mbit/s or without information each quarter.

## Sites, Not Coverage, of Mobile Networks

Arcep's list of mobile sites gives where each operator transmits and with which technologies, the sites with an equivalent isotropic radiated power above 5 W ([Arcep (2026b)](#ref-Arc2026b)), and not where the signal is received: a site behind a ridge may not serve a valley within the Radius. The tab Mobile Coverage of Rural Accessibility and Connectivity counts the sites within the Radius, with the km to the nearest site of each technology, and reads the sites of metropolitan France only.

## Tests Taken by Those Who Choose to Test

Ookla's tiles hold the tests that users of the Speedtest applications chose to take, with GPS-quality location; a fixed tile holds tests taken from mobile devices over WiFi or ethernet, and the tiles may be re-aggregated to honour data subject access requests, so the tests, tiles and metrics read at different times can vary ([Ookla (2026)](#ref-Ook2026a)). The tab Measured Speeds of Rural Accessibility and Connectivity weights each tile's mean by its tests; a quarter of few tests in the countryside gives an uncertain mean, which the Next Step Tiles and Tests shows.

## References

<a id="ref-Arc2026a"></a>Arcep (2026a). Ma connexion internet : données ouvertes. [data.arcep.fr/fixe/maconnexioninternet](https://data.arcep.fr/fixe/maconnexioninternet/)

<a id="ref-Arc2026b"></a>Arcep (2026b). Sites fournissant un service mobile. [data.arcep.fr/mobile/sites/documentation_sites.md](https://data.arcep.fr/mobile/sites/documentation_sites.md)

<a id="ref-DFFKM...2021a"></a>Dijkstra, L., Florczyk, A. J., Freire, S., Kemper, T., Melchiorri, M., Pesaresi, M. and Schiavina, M. (2021). Applying the Degree of Urbanisation to the Globe: A New Harmonised Definition Reveals a Different Picture of Global Urbanisation. *Journal of Urban Economics*, 125, 103312. [doi:10.1016/j.jue.2020.103312](https://doi.org/10.1016/j.jue.2020.103312)

<a id="ref-EC2024a"></a>European Commission (2024). *GHSL Data Package 2023*. Luxembourg: Publications Office of the European Union. [doi:10.2760/098587](https://doi.org/10.2760/098587)

<a id="ref-Eur2021a"></a>Eurostat (2021). *Applying the Degree of Urbanisation: A Methodological Manual to Define Cities, Towns and Rural Areas for International Comparisons, 2021 Edition*. Luxembourg: Publications Office of the European Union. [doi:10.2785/706535](https://doi.org/10.2785/706535)

<a id="ref-Hak2010a"></a>Haklay, M. (2010). How Good is Volunteered Geographical Information? A Comparative Study of OpenStreetMap and Ordnance Survey Datasets. *Environment and Planning B: Planning and Design*, 37(4), 682–703. [doi:10.1068/b35097](https://doi.org/10.1068/b35097)

<a id="ref-Mob2026a"></a>MobilityData (2026). GTFS Schedule Reference. [gtfs.org/documentation/schedule/reference](https://gtfs.org/documentation/schedule/reference/)

<a id="ref-Ook2026a"></a>Ookla (2026). Speedtest by Ookla Global Fixed and Mobile Network Performance Map Tiles. [github.com/teamookla/ookla-open-data](https://github.com/teamookla/ookla-open-data)

<a id="ref-SFM2023a"></a>Schiavina, M., Freire, S. and MacManus, K. (2023). GHS-POP R2023A - GHS population grid multitemporal (1975-2030). [doi:10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe](https://doi.org/10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe)

<a id="ref-UNH2025b"></a>United Nations Human Settlements Programme (2025). SDG indicator metadata: Indicator 11.2.1, Proportion of population that has convenient access to public transport, by sex, age and persons with disabilities. [unstats.un.org/sdgs/metadata/files/Metadata-11-02-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-11-02-01.pdf)

<a id="ref-WNVGB...2020a"></a>Weiss, D. J., Nelson, A., Vargas-Ruiz, C. A., Gligorić, K., Bavadekar, S., Gabrilovich, E., Bertozzi-Villa, A., Rozier, J., Gibson, H. S., Shekel, T., Kamath, C., Lieber, A., Schulman, K., Shao, Y., Qarkaxhija, V., Nandi, A. K., Keddie, S. H., Rumisha, S., Amratia, P., Arambepola, R., Chestnutt, E. G., Millar, J. J., Symons, T. L., Cameron, E., Battle, K. E., Bhatt, S. and Gething, P. W. (2020). Global Maps of Travel Time to Healthcare Facilities. *Nature Medicine*, 26(12), 1835–1838. [doi:10.1038/s41591-020-1059-1](https://doi.org/10.1038/s41591-020-1059-1)

<a id="ref-WB2024b"></a>World Bank (2024). SDG indicator metadata: Indicator 9.1.1, Proportion of the rural population who live within 2 km of an all-season road. [unstats.un.org/sdgs/metadata/files/Metadata-09-01-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-09-01-01.pdf)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Decision Guide](decision-guide.md) · [Rural Access Index](rural-access-index.md) · [Travel Time to Services](travel-time.md) · [Public Transport Access](public-transport-access.md) · [Fixed Broadband](fixed-broadband.md) · [Mobile Sites](mobile-sites.md) · [Measured Speeds](measured-speeds.md)
