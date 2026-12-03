# Urban Mobility and Traffic — Overview

## Urban Mobility in the Software of Smart Cities

Urban mobility is among the first domains of smart-city software: traffic counts from detectors in the roadway, the control of traffic signals, the timetables of public transport, and the stations of bike-sharing systems. Much of these data is now open. Cities publish counts from their detectors, as the Ville de Paris does for its permanent counters ([Ville de Paris (2026a)](#ref-VdP2026a)); transit agencies publish their timetables in the General Transit Feed Specification, GTFS ([MobilityData (2026a)](#ref-Mob2026a)); and bike-sharing systems publish their stations in real time in the General Bikeshare Feed Specification, GBFS ([MobilityData (2026b)](#ref-Mob2026b)). Urban Mobility and Traffic reads each of these into DuckDB and computes, for each, a measure from the literature of traffic and transport.

## Road Traffic: Flow, Occupancy and Capacity

A detector in the roadway counts the vehicles that pass in each hour, the flow, and the share of the time a vehicle is over it, the occupancy, which rises with the density of vehicles on the road. Greenshields measured the speeds of groups of vehicles on two- and three-lane roads in Ohio and found that their mean speed falls as their number rises ([Greenshields (1935)](#ref-Gre1935a)); the relation between flow and density, or occupancy, has since been called the fundamental diagram. Traffic Flow fits it to the counts of one road section of Paris, and gives the section's capacity, the occupancy at which congestion starts, and the share of the hours congested. The method is in [Fundamental Diagram](fundamental-diagram.md).

## Traffic Signals: Fixed-Time Settings by Webster's Method

At a signalised junction the approaches take turns to move, and the cycle and the greens decide how long vehicles wait. Webster gave a formula for the cycle that minimises the mean delay of the vehicles, and the rule of sharing the green among the phases in proportion to their flow ratios ([Webster (1958)](#ref-Web1958a)); Allsop defined the reserve capacity of a junction, by how much its flows can all grow while the signals still serve them ([Allsop (1972)](#ref-All1972a)). Signal Timing applies both to a junction of Paris whose approaches are counted, with the lanes of each approach from OpenStreetMap. The method, and what it leaves out, is in [Signal Timing](signal-timing.md).

## Public Transport: The Service of a GTFS Timetable

A GTFS timetable gives every trip of every route, with its times at each stop and the days it runs. Wong showed that such feeds serve the analyses of transit service that planners make, at the level of stops, routes and whole systems ([Wong (2013)](#ref-Won2013a)). Public Transit counts, for each route on a day, its trips, the minutes between departures at the peak, the time of a trip, and the most vehicles under way at once; Ceder's book covers the planning of frequencies, timetables and fleets that these measures inform ([Ceder (2016)](#ref-Ced2016a)). The method is in [Transit Service](transit-service.md).

## Bike Sharing: Stations, Bikes and Docks

A docked bike-sharing system has stations where a bike is taken and left. Its GBFS feed gives, for each station, its place and capacity in station_information, and the bikes and free docks it has now in station_status ([MobilityData (2026b)](#ref-Mob2026b)). Fishman, Washington and Haworth's review found convenience the main reason members give for using bike sharing ([Fishman, Washington and Haworth (2013)](#ref-FWH2013a)), and a station without a bike, or without a free dock, is where the service fails. Bike Sharing reads the stations of a system now, and finds the empty and the full ones; the method is in [Bike Sharing](bike-sharing.md).

## Micromobility: A Trip by Shared Bike

A trip by shared bike is three legs: a walk to a station with a bike, a ride, and a walk from a station with a free dock. Micromobility Routing builds the networks of walking and cycling from the streets of OpenStreetMap ([Haklay and Weber (2008)](#ref-HW2008a)), chooses the two stations, and finds the fastest path of each leg by Dijkstra's algorithm ([Dijkstra (1959)](#ref-Dij1959a)), beside the walk all the way. The method is in [Micromobility Routing](micromobility-routing.md).

## References

<a id="ref-All1972a"></a>Allsop, R. E. (1972). Estimating the traffic capacity of a signalized road junction. *Transportation Research*, 6(3), 245–255. [doi:10.1016/0041-1647(72)90017-2](https://doi.org/10.1016/0041-1647(72)90017-2)

<a id="ref-Ced2016a"></a>Ceder, A. (2016). *Public Transit Planning and Operation: Modeling, Practice and Behavior* (2nd ed.). Boca Raton: CRC Press. [doi:10.1201/b18689](https://doi.org/10.1201/b18689)

<a id="ref-Dij1959a"></a>Dijkstra, E. W. (1959). A Note on Two Problems in Connexion with Graphs. *Numerische Mathematik*, 1(1), 269–271. [doi:10.1007/BF01386390](https://doi.org/10.1007/BF01386390)

<a id="ref-FWH2013a"></a>Fishman, E., Washington, S. and Haworth, N. (2013). Bike Share: A Synthesis of the Literature. *Transport Reviews*, 33(2), 148–165. [doi:10.1080/01441647.2013.775612](https://doi.org/10.1080/01441647.2013.775612)

<a id="ref-Gre1935a"></a>Greenshields, B. D. (1935). A Study of Traffic Capacity. *Highway Research Board Proceedings*. [trid.trb.org/view/120649](https://trid.trb.org/view/120649)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-Mob2026a"></a>MobilityData (2026a). GTFS Schedule Reference. [gtfs.org/documentation/schedule/reference](https://gtfs.org/documentation/schedule/reference/)

<a id="ref-Mob2026b"></a>MobilityData (2026b). General Bikeshare Feed Specification (GBFS) Reference. [gbfs.org/documentation/reference](https://gbfs.org/documentation/reference/)

<a id="ref-VdP2026a"></a>Ville de Paris (2026a). Comptage routier - Données trafic issues des capteurs permanents. [opendata.paris.fr/explore/dataset/comptages-routiers-permanents](https://opendata.paris.fr/explore/dataset/comptages-routiers-permanents/)

<a id="ref-Web1958a"></a>Webster, F. V. (1958). *Traffic Signal Settings*. Road Research Technical Paper 39, Road Research Laboratory. London: Her Majesty's Stationery Office. [trid.trb.org/view/113579](https://trid.trb.org/view/113579)

<a id="ref-Won2013a"></a>Wong, J. (2013). Leveraging the General Transit Feed Specification for Efficient Transit Analysis. *Transportation Research Record: Journal of the Transportation Research Board*, 2338(1), 11–19. [doi:10.3141/2338-02](https://doi.org/10.3141/2338-02)

## See Also
- [Factsheet](factsheet.md) · [Fundamental Diagram](fundamental-diagram.md) · [Signal Timing](signal-timing.md) · [Transit Service](transit-service.md) · [Bike Sharing](bike-sharing.md) · [Micromobility Routing](micromobility-routing.md) · [Decision Guide](decision-guide.md)
