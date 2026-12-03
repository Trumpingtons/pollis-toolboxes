# Rural Accessibility and Connectivity — Factsheet

**Rural Accessibility and Connectivity** computes, from open data that needs no account, six views of how the residents of an area are connected: the Rural Access Index, SDG indicator 9.1.1 ([World Bank (2024)](#ref-WB2024b)), from OpenStreetMap's roads ([Haklay and Weber (2008)](#ref-HW2008a)) and the GHSL's population grid ([Schiavina, Freire and MacManus (2023)](#ref-SFM2023a)); the minutes by road to the nearest services; the residents near a stop served by a GTFS timetable, after SDG indicator 11.2.1 ([United Nations Human Settlements Programme (2025)](#ref-UNH2025b)); the premises of a French commune eligible to each rate and technology of fixed broadband ([Arcep (2026a)](#ref-Arc2026a)); the mobile sites around a place in France ([Arcep (2026b)](#ref-Arc2026b)); and the speeds measured by Speedtest's users, rural against urban ([Ookla (2026)](#ref-Ook2026a)).

| Item | Rural Accessibility and Connectivity panel |
|---|---|
| **Purpose** | How many rural residents live within 2 km of a road open all year, how many minutes by road separate the residents from a doctor, a pharmacy, a school and a supermarket, how many live near a stop with service, which download rates and technologies the premises of a French commune can have and how fast fibre came, which operators and technologies serve a place in France and which sites the rural programmes built, and how fast fixed and mobile connections are in practice in the countryside and in town |
| **Input** | A place by Longitude and Latitude, with a Radius, for every tab but Fixed Broadband; for Rural Access Index the Distance; for Travel Time to Services the Search Beyond; for Public Transport the GTFS Timetable, the Walk and the Departures a Day; for Fixed Broadband the Commune and Rates By; for Measured Speeds the From; Residents of, 2020 or 2025, for the tabs that count residents |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`ghsl_square`, `urban_clusters`, `nearest_point`, `share_within`, `osm_streets`, `road_points`, `street_network`, `nearest_node`, `osm_services`, `time_to_nearest`, `gtfs_feed`, `gtfs_day`, `stop_departures`, `arcep_broadband`, `arcep_sites`, `ookla_quarters`, `ookla_tiles`, `quadkey`, `around`), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl), [ArchGDAL.jl](https://github.com/yeesian/ArchGDAL.jl) |
| **Tabs** | Rural Access Index; Travel Time to Services; Public Transport; Fixed Broadband; Mobile Coverage; Measured Speeds |
| **Account** | None |
| **Examples** | Leishan, a county of Miao villages in the mountains of Guizhou, China, for Rural Access Index; the West Coast of New Zealand's South Island between Greymouth and Hokitika for Travel Time to Services; Aspen, Colorado, with the timetable of the Roaring Fork Transportation Authority, for Public Transport; Florac Trois Rivières, in the Cévennes, France, for Fixed Broadband and Mobile Coverage; Armidale, in the New England region of New South Wales, Australia, for Measured Speeds |

## What Each Tab of Rural Accessibility and Connectivity Computes

| Tab | Data | Computation | Table |
|---|---|---|---|
| Rural Access Index | OpenStreetMap's roads 5 km beyond the area, through the Overpass API, and the GHSL's residents of each cell of 100 m | The metres from each cell to the nearest all-season road, the urban clusters of the Degree of Urbanisation, and the share of the rural residents, and of all residents, within the Distance; the residents by distance to a road | `segments` |
| Travel Time to Services | OpenStreetMap's roads and its doctors, clinics, hospitals, pharmacies, schools and supermarkets within the area and the Search Beyond around it, and the GHSL's residents | The minutes by car from each cell to the nearest of each service, the median minutes of the residents, and their share within 15 minutes, 15 to 30 and beyond 30 | `segments`, `services` |
| Public Transport | A GTFS timetable, and the GHSL's residents | The departures and routes of each stop on a Tuesday, Wednesday or Thursday, the share of the residents within the Walk of a stop with the Departures a Day, rural and urban, the busiest stops, and the days without a trip | `stops`, `day_trips`, `stop_service` |
| Fixed Broadband | Arcep's statistics of every commune of France each quarter since 2020 | The share of premises eligible to each download rate and technology in the last quarter, in the commune, its department and France, and fibre, 30 Mbit/s and DSL quarter by quarter | `broadband` |
| Mobile Coverage | Arcep's sites of metropolitan France of the last quarter, and its count of 5G sites | The sites within the Radius of each operator by technology, capacity, programme and sharing, the km to the nearest with 4G and 5G, and the years 5G opened | `sites`, `history`, `near` |
| Measured Speeds | Ookla's fixed and mobile tiles of each quarter since the From, from Amazon S3, and the GHSL's residents | The mean download of each quarter weighted by tests, rural and urban, fixed and mobile, and of the first and last years | `fixed_tiles`, `mobile_tiles`, `speeds` |

## Files Kept in the Folder of Rural Accessibility and Connectivity

The panel keeps its downloads in the folder connectivity of the Folder: the answers of the Overpass API for each box, the tiles of the GHSL, the GTFS timetable, downloaded again each day, Arcep's files in the folder arcep, those of fixed broadband once for each quarter and the mobile sites again when a newer quarter is out, and Ookla's tiles in the folder ookla, one file for each kind, quarter and box. The first run of Measured Speeds reads every quarter from Ookla's files, two or three minutes for each kind from 2019. The Export Next Steps write their files in the folder connectivity.

## Attribution of the Data of Rural Accessibility and Connectivity

OpenStreetMap's data are under the Open Database License, which asks for credit to OpenStreetMap and its contributors ([OpenStreetMap Foundation (2026)](#ref-OSMF2026b)); the GHSL's grids are provided free of charge, their reuse authorised provided the source is acknowledged ([European Commission (2024)](#ref-EC2024a)); Arcep's data are under the Licence Ouverte ([Arcep (2026a)](#ref-Arc2026a)); and Ookla's tiles under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 licence, with the statement Ookla asks for: Speedtest® by Ookla® Global Fixed and Mobile Network Performance Maps, accessed from AWS, Ookla trademarks used under licence and reprinted with permission ([Ookla (2026)](#ref-Ook2026a)).

## What the Next Steps of Rural Accessibility and Connectivity Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Residents by Distance to a Road, Residents Far From a Road, Residents by Travel Time, Minutes to Each Service, Stops and Their Departures, Trips Day by Day, Fibre Quarter by Quarter, Download Rates Now, Sites on the Map, 5G in the Department, Speeds Quarter by Quarter, Tiles of the Last Quarter | The rural and urban residents at each distance from a road; the cells beyond the Distance on a map; the share of residents reaching each service within each number of minutes; the minutes of each cell on a map, a layer for each service; the stops by departures on a map; the trips of every day of the timetable; the share eligible to fibre each quarter; the share eligible to each rate; the sites by operator on a map; the 5G sites of each operator in the department; the mean download of each quarter; the tiles of the last quarter on a map |
| Diagnose | Roads and Their Surfaces, A Stricter All-Season Rule, Services Found, Distance to the Network, Stops Without Service, Premises and Unknowns, Shared Sites, Tiles and Tests | The km of each class of highway and the share with a surface tag; the index without unpaved and gravel roads; each service read; the residents by distance to the road network; the stops without a departure; the premises and those not eligible or unknown each quarter; the shared sites; the tiles, tests and devices of each quarter |
| Interpret | Access at Other Distances, Rural and Urban Residents, Access With More Service, Communes of the Department, DSL Quarter by Quarter, Programmes for Rural Coverage, Tests by Download Rate | The index at 1, 2, 3, 5 and 10 km; the shares within 15 and 30 minutes, rural and urban; the share near a stop with 1 to 100 departures; the commune among those of its department; the communes without DSL each quarter; the sites of the rural programmes around the place, in the department and in France; the tests in tiles below 8, 30 and 100 Mbit/s |
| Export | Save the Cells, Save the Travel Times, Save the Stops, Save the Commune, Save the Sites, Save the Tiles | The tables of the tab, as CSV files |

## References

<a id="ref-Arc2026a"></a>Arcep (2026a). Ma connexion internet : données ouvertes. [data.arcep.fr/fixe/maconnexioninternet](https://data.arcep.fr/fixe/maconnexioninternet/)

<a id="ref-Arc2026b"></a>Arcep (2026b). Sites fournissant un service mobile. [data.arcep.fr/mobile/sites/documentation_sites.md](https://data.arcep.fr/mobile/sites/documentation_sites.md)

<a id="ref-EC2024a"></a>European Commission (2024). *GHSL Data Package 2023*. Luxembourg: Publications Office of the European Union. [doi:10.2760/098587](https://doi.org/10.2760/098587)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-Ook2026a"></a>Ookla (2026). Speedtest by Ookla Global Fixed and Mobile Network Performance Map Tiles. [github.com/teamookla/ookla-open-data](https://github.com/teamookla/ookla-open-data)

<a id="ref-OSMF2026b"></a>OpenStreetMap Foundation (2026). Copyright and License. [www.openstreetmap.org/copyright](https://www.openstreetmap.org/copyright)

<a id="ref-SFM2023a"></a>Schiavina, M., Freire, S. and MacManus, K. (2023). GHS-POP R2023A - GHS population grid multitemporal (1975-2030). [doi:10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe](https://doi.org/10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe)

<a id="ref-UNH2025b"></a>United Nations Human Settlements Programme (2025). SDG indicator metadata: Indicator 11.2.1, Proportion of population that has convenient access to public transport, by sex, age and persons with disabilities. [unstats.un.org/sdgs/metadata/files/Metadata-11-02-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-11-02-01.pdf)

<a id="ref-WB2024b"></a>World Bank (2024). SDG indicator metadata: Indicator 9.1.1, Proportion of the rural population who live within 2 km of an all-season road. [unstats.un.org/sdgs/metadata/files/Metadata-09-01-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-09-01-01.pdf)

## See Also
- [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Rural Access Index](rural-access-index.md) · [Travel Time to Services](travel-time.md) · [Public Transport Access](public-transport-access.md) · [Fixed Broadband](fixed-broadband.md) · [Mobile Sites](mobile-sites.md) · [Measured Speeds](measured-speeds.md)
