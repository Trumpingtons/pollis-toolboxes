# Collection Rounds

## The Routing of Waste Collection

Dantzig and Ramser posed the truck dispatching problem: the routing of a fleet of gasoline delivery trucks between a bulk terminal and a large number of service stations, assigning stations to trucks so that the stations' demands are satisfied and the total mileage covered by the fleet is a minimum ([Dantzig and Ramser (1959)](#ref-DR1959a)). Beliën, De Boeck and Van Ackere reviewed the literature on municipal solid waste collection and management problems, with a particular focus on vehicle routing problems, and classified the papers into categories ([Beliën, De Boeck and Van Ackere (2014)](#ref-BDV2014a)). The tab Collection Route of Smart Waste and Circular Economy builds the simplest such round: one vehicle, which visits each site due once and returns to where it started.

## The Sites Due on a Day

Collection Route groups the smart bins of Wyndham City Council by site, each site at the mean position of its bins ([Wyndham City Council (2023)](#ref-WCC2023a)). A site is due on the Day when one of its bins has a reading at or above the level of Due At: the bin's own threshold, at which it reports itself full, or a fullness of 6, 8 or 10. The round starts and ends at the Start Site, which is visited whether or not a bin of it is due. A Month of Rounds gives, for each day of the month of the Day, the sites due and the minutes of their round, and says which days have no readings.

## Travel Times on OpenStreetMap's Streets

The function `osm_streets` of SmartRegions.jl reads the streets of OpenStreetMap around the sites from the Overpass API, and `street_network` makes of them the directed graph a vehicle may use: one-way streets one way, at the speed limit, or else at a speed for the class of the road. The function `nearest_node` snaps each site to the nearest node of the largest part of the graph in which every node reaches every other, and gives the distance in metres; `travel_matrix` gives the minutes and kilometres of the fastest path between every pair of sites. Because of one-way streets, the minutes from one site to another can differ from the minutes back. Snapping Check gives each site's distance to its node and the minutes to and from the Start Site.

## The Nearest-Neighbour Rule

The function `collection_tour` of SmartRegions.jl starts a round at the Start Site and goes each time to the nearest site not yet visited, by travel time, until every site due is visited, then returns to the start. Rosenkrantz, Stearns and Lewis showed that, for the nearest neighbor method, the ratio of the tour length obtained to the minimal tour length is bounded above by a logarithmic function of the number of nodes, and gave a logarithmic lower bound on its worst case ([Rosenkrantz, Stearns and Lewis (1977)](#ref-RSL1977a)): the round is good but not necessarily the shortest.

## Improving a Round by Reversing Stretches

Croes gave a method for solving traveling-salesman problems that improves a tour by reversing the order of the stops of a stretch of it ([Croes (1958)](#ref-Cro1958a)), a move now known as 2-opt. The function `collection_tour` tries every stretch of the round that does not include its start, keeps a reversal whenever it shortens the round, and stops when no reversal does. Since reversing a stretch also reverses the direction in which its streets are driven, the minutes of the whole round are computed again for each reversal, so that one-way streets count. The round that results cannot be shortened by reversing a single stretch, which does not make it the shortest of all rounds.

## What the Round Leaves Out

The minutes of Collection Route are minutes of driving between the sites, at the speeds of the street network: they leave out the time to empty the bins, traffic, the capacity of the vehicle and the trip to a depot or a transfer station. Collection Route sets the round through the sites due beside a round of every site, by the same method; Due Levels gives the mean sites due a day and the mean minutes of the rounds over a month for the bins' thresholds and for a fullness of 6, 8 and 10.

## References

<a id="ref-BDV2014a"></a>Beliën, J., De Boeck, L. and Van Ackere, J. (2014). Municipal Solid Waste Collection and Management Problems: A Literature Review. *Transportation Science*, 48(1), 78–102. [doi:10.1287/trsc.1120.0448](https://doi.org/10.1287/trsc.1120.0448)

<a id="ref-Cro1958a"></a>Croes, G. A. (1958). A Method for Solving Traveling-Salesman Problems. *Operations Research*, 6(6), 791–812. [doi:10.1287/opre.6.6.791](https://doi.org/10.1287/opre.6.6.791)

<a id="ref-DR1959a"></a>Dantzig, G. B. and Ramser, J. H. (1959). The Truck Dispatching Problem. *Management Science*, 6(1), 80–91. [doi:10.1287/mnsc.6.1.80](https://doi.org/10.1287/mnsc.6.1.80)

<a id="ref-RSL1977a"></a>Rosenkrantz, D. J., Stearns, R. E. and Lewis, P. M., II (1977). An Analysis of Several Heuristics for the Traveling Salesman Problem. *SIAM Journal on Computing*, 6(3), 563–581. [doi:10.1137/0206041](https://doi.org/10.1137/0206041)

<a id="ref-WCC2023a"></a>Wyndham City Council (2023). Wyndham Smart Bin Daily Fill level. [data.gov.au/data/dataset/wyndham-smart-bin-fill-level-historical](https://data.gov.au/data/dataset/wyndham-smart-bin-fill-level-historical)

## See Also
- [Overview](overview.md) · [Bin Sensors](bin-sensors.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
