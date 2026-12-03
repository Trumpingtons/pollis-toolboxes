# Micromobility Routing

## A Trip by Shared Bike in Three Legs

A trip by a docked shared bike has three legs: a walk from the origin to a station with a bike to rent, a ride to a station with a free dock, and a walk from there to the destination. Micromobility Routing finds the three on the streets of OpenStreetMap ([Haklay and Weber (2008)](#ref-HW2008a)), with the stations of a bike-sharing system as its GBFS feed gives them now ([MobilityData (2026b)](#ref-Mob2026b)), and sets the door-to-door time beside that of walking all the way. The example is a trip from the Gare de Lyon to the Centre Pompidou with Vélib' Métropole ([Syndicat Autolib' Vélib' Métropole (2026)](#ref-AVM2026a)).

## The Networks of Walking and Cycling

Micromobility Routing reads the streets of OpenStreetMap over a box around the Origin and the Destination from the Overpass API ([Olbricht (2026)](#ref-Olb2026a)), and builds two networks from them with SmartRegions.jl, as Route and Network Analysis does: one of walking, on footways, paths and steps as well as roads, in both directions, at 4.8 km/h, and one of cycling, on cycleways and roads, respecting one-way streets unless they are open to cycles, at 15 km/h. The Cycling Speed scales the minutes of the ride; the walks keep the speed of walking. The networks are graphs of Graphs.jl ([Fairbanks et al. (2021)](#ref-FBSHE...2021a)), whose edges are the segments of the streets, weighted by their travel time.

## How Micromobility Routing Chooses the Stations

The nearest station in a straight line is not always the nearest on foot: a river, a railway or a block may lie between. Micromobility Routing takes the five stations nearest the Origin in a straight line that are renting and returning and have a bike, or an electric bike with Bike at Electric, finds the walk to each on the network of walking, and keeps the one with the shortest walk. At the Destination it does the same with the five nearest stations with a free dock. Other Stations lists the five considered at each end, with their walking minutes, bikes and free docks.

## Fastest Paths by Dijkstra's Algorithm

Each leg is the fastest path between two nodes of its network, found by Dijkstra's algorithm, which finds the path of least total length between two nodes of a graph whose edges have non-negative lengths ([Dijkstra (1959)](#ref-Dij1959a)); here the lengths are the travel times of the segments. The Origin, the Destination and the two stations are snapped to their nearest nodes, and Snapping Distances gives how far each is from its node: a long distance shows a point away from the streets of the network, such as in a square, a park or a building.

## Reading the Door-to-Door Time

Time Breakdown gives the share of the door-to-door time spent walking and riding, and the minutes saved against walking all the way. The time of a trip by Micromobility Routing leaves out the time of taking a bike from its dock and returning it, waiting at junctions, and finding a station empty or full on arrival: the bikes and docks are those of the moment the feed was read. The table `trip` holds the three legs as lines, with their minutes and kilometres.

## References

<a id="ref-Dij1959a"></a>Dijkstra, E. W. (1959). A Note on Two Problems in Connexion with Graphs. *Numerische Mathematik*, 1(1), 269–271. [doi:10.1007/BF01386390](https://doi.org/10.1007/BF01386390)

<a id="ref-FBSHE...2021a"></a>Fairbanks, J., Besançon, M., Schölly, S., Hoffimann, J., Eubank, N. and Karpinski, S. (2021). JuliaGraphs/Graphs.jl: an optimized graphs package for the Julia programming language. [github.com/JuliaGraphs/Graphs.jl](https://github.com/JuliaGraphs/Graphs.jl)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-Mob2026b"></a>MobilityData (2026b). General Bikeshare Feed Specification (GBFS) Reference. [gbfs.org/documentation/reference](https://gbfs.org/documentation/reference/)

<a id="ref-Olb2026a"></a>Olbricht, R. (2026). Overpass API. [github.com/drolbr/Overpass-API](https://github.com/drolbr/Overpass-API)

<a id="ref-AVM2026a"></a>Syndicat Autolib' Vélib' Métropole (2026). Vélib - Vélos et bornes - Disponibilité temps réel. [opendata.paris.fr/explore/dataset/velib-disponibilite-en-temps-reel](https://opendata.paris.fr/explore/dataset/velib-disponibilite-en-temps-reel/)

## See Also
- [Bike Sharing](bike-sharing.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Factsheet](factsheet.md)
