# Urban Mobility and Traffic — Factsheet

**Urban Mobility and Traffic** computes, from open data that needs no account, five measures of how a city moves: the fundamental diagram of a road section and the timings of a signalised junction from the permanent traffic counters of Paris ([Ville de Paris (2026a)](#ref-VdP2026a)), the service of each route of a GTFS timetable ([MobilityData (2026a)](#ref-Mob2026a)), the stations of a bike-sharing system from its GBFS feed ([MobilityData (2026b)](#ref-Mob2026b)), and a trip by shared bike on the streets of OpenStreetMap ([Haklay and Weber (2008)](#ref-HW2008a)). The panel of the Smart Regions Toolbox reads the data into DuckDB with DuckDB.jl and DuckDB's spatial extension, and draws its charts with ECharts.jl ([Raasveldt and Mühleisen (2026)](#ref-RM2026a); [DuckDB Labs and contributors (2026)](#ref-DDBL2026b); [Zwitch (2026)](#ref-Zwi2026a)).

| Item | Urban Mobility and Traffic panel |
|---|---|
| **Purpose** | Road capacity and congestion, fixed-time signal settings, the service of a transit timetable, the state of a bike-sharing system, and door-to-door trips by shared bike |
| **Input** | A Road Section or a Junction of the counters of Paris and the Days counted; a GTFS Feed and a Service Date; a GBFS Feed; an Origin and a Destination |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`road_sections`, `road_hours`, `counter_summary`, `fundamental_diagram`, `junction_approaches`, `approach_lanes`, `signal_phases`, `webster`, `gtfs_feed`, `gtfs_day`, `route_service`, `gbfs_stations`, with `osm_streets`, `street_network`, `nearest_node` and `fastest_route`), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl), with DuckDB's spatial extension |
| **Tabs** | Traffic Flow; Signal Timing; Public Transit; Bike Sharing; Micromobility Routing |
| **Account** | None |
| **Examples** | The Boulevard Périphérique at Passy and La Muette; the crossing of the Rue de Tolbiac and the Avenue d'Italie; Rome's timetable; Vélib' Métropole; from the Gare de Lyon to the Centre Pompidou |

## What Each Tab of Urban Mobility and Traffic Computes

| Tab | Data | Computation | Table |
|---|---|---|---|
| Traffic Flow | Hourly flow and occupancy of a road section of Paris | A triangular fundamental diagram fitted by least squares | `hours`, `sections` |
| Signal Timing | Hourly flows of the sections that end at a junction; their lanes in OpenStreetMap | Webster's cycle, greens, degrees of saturation and delays at the peak hour of the weekdays ([Webster (1958)](#ref-Web1958a)) | `timings`, `approaches`, `hours` |
| Public Transit | A GTFS timetable, Rome's in the example ([Roma Servizi per la Mobilità (2026)](#ref-RSM2026a)) | The trips, peak headway, trip times and vehicles of each route on a day | `service`, `day_trips` |
| Bike Sharing | The GBFS feed of a system, Vélib' Métropole in the example ([Syndicat Autolib' Vélib' Métropole (2026)](#ref-AVM2026a)) | Bikes, electric bikes and free docks of every station now; empty and full stations | `stations` |
| Micromobility Routing | The same GBFS feed and the streets of OpenStreetMap | A walk to a station with a bike, a ride, and a walk from a station with a free dock, by Dijkstra's algorithm ([Dijkstra (1959)](#ref-Dij1959a)) | `trip`, `stations`, `network` |

## Files Kept in the Folder of Urban Mobility and Traffic

The panel keeps its downloads in the folder urbanmobility of the Folder. The road sections of Paris are downloaded once, and the hourly counts once a day, in a file named after the sections, the Days and the date. The ways of OpenStreetMap around a junction, and the streets of a trip, are read once from the Overpass API and kept ([Olbricht (2026)](#ref-Olb2026a)). A GTFS timetable given by its address is downloaded again each day; each read of a GBFS feed is kept, with the time of the download in its name, in the folder gbfs. The Export Next Steps write their CSV and GeoParquet files to the folder urbanmobility.

## What the Next Steps of Urban Mobility and Traffic Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Fundamental Diagram, Flow by Hour of Day, Section on a Map, Junction on a Map, Approach Flows by Hour, Headways of the Busiest Routes, Stops on a Map, Stations on a Map, Trip on a Map | The hours counted with the triangle; the daily profile; the section, junction, stops, stations or trip on a map; the flows of each approach; the peak headways |
| Diagnose | Sections with Counters, Hours Counted, Lanes and Saturation, Junctions with Counters, Timetable Check, Station Check, Snapping Distances | Other sections or junctions to choose; hours missing or with no occupancy; where the lanes come from; trips without times; stations closed or not reporting; how far the points are from the streets |
| Compare | Each Month Fitted, Timings by Hour, Weekday, Saturday and Sunday, Change Since the First Download, Other Stations | The diagram month by month; the timings at each hour; the service on three days; the stations against an earlier download; the stations considered at each end |
| Interpret | Congested Hours, Reserve Capacity, Fleet for a Target Headway, Frequent Routes, Empty and Full Stations, Time Breakdown | When the section congests; how far the flows could grow ([Allsop (1972)](#ref-All1972a)); the vehicles a headway needs; the routes that run often; where bikes or docks are missing; walking and riding time |
| Export | Save Hours as CSV, Save Timings as CSV, Save Service as CSV, Save Stations as GeoParquet, Save Trip as GeoParquet | The tables of the tab, as files |

## References

<a id="ref-All1972a"></a>Allsop, R. E. (1972). Estimating the traffic capacity of a signalized road junction. *Transportation Research*, 6(3), 245–255. [doi:10.1016/0041-1647(72)90017-2](https://doi.org/10.1016/0041-1647(72)90017-2)

<a id="ref-Dij1959a"></a>Dijkstra, E. W. (1959). A Note on Two Problems in Connexion with Graphs. *Numerische Mathematik*, 1(1), 269–271. [doi:10.1007/BF01386390](https://doi.org/10.1007/BF01386390)

<a id="ref-DDBL2026b"></a>DuckDB Labs and contributors (2026). duckdb-spatial: Geospatial extension for DuckDB. [github.com/duckdb/duckdb-spatial](https://github.com/duckdb/duckdb-spatial)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-Mob2026a"></a>MobilityData (2026a). GTFS Schedule Reference. [gtfs.org/documentation/schedule/reference](https://gtfs.org/documentation/schedule/reference/)

<a id="ref-Mob2026b"></a>MobilityData (2026b). General Bikeshare Feed Specification (GBFS) Reference. [gbfs.org/documentation/reference](https://gbfs.org/documentation/reference/)

<a id="ref-Olb2026a"></a>Olbricht, R. (2026). Overpass API. [github.com/drolbr/Overpass-API](https://github.com/drolbr/Overpass-API)

<a id="ref-RM2026a"></a>Raasveldt, M. and Mühleisen, H. (2026). DuckDB.jl: The DuckDB Julia package. [github.com/duckdb/DuckDB.jl](https://github.com/duckdb/DuckDB.jl)

<a id="ref-RSM2026a"></a>Roma Servizi per la Mobilità (2026). Open data e controllo satellitare del trasporto pubblico (AVM). [romamobilita.it/it/tecnologie/open-data](https://romamobilita.it/it/tecnologie/open-data)

<a id="ref-AVM2026a"></a>Syndicat Autolib' Vélib' Métropole (2026). Vélib - Vélos et bornes - Disponibilité temps réel. [opendata.paris.fr/explore/dataset/velib-disponibilite-en-temps-reel](https://opendata.paris.fr/explore/dataset/velib-disponibilite-en-temps-reel/)

<a id="ref-VdP2026a"></a>Ville de Paris (2026a). Comptage routier - Données trafic issues des capteurs permanents. [opendata.paris.fr/explore/dataset/comptages-routiers-permanents](https://opendata.paris.fr/explore/dataset/comptages-routiers-permanents/)

<a id="ref-Web1958a"></a>Webster, F. V. (1958). *Traffic Signal Settings*. Road Research Technical Paper 39, Road Research Laboratory. London: Her Majesty's Stationery Office. [trid.trb.org/view/113579](https://trid.trb.org/view/113579)

<a id="ref-Zwi2026a"></a>Zwitch, R. (2026). ECharts.jl: Julia Package for the Apache ECharts v6 Visualization Library. [github.com/randyzwitch/ECharts.jl](https://github.com/randyzwitch/ECharts.jl)

## See Also
- [Overview](overview.md) · [Fundamental Diagram](fundamental-diagram.md) · [Signal Timing](signal-timing.md) · [Transit Service](transit-service.md) · [Bike Sharing](bike-sharing.md) · [Micromobility Routing](micromobility-routing.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
