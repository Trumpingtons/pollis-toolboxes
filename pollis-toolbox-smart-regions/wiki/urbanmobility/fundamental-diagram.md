# Fundamental Diagram

## Flow, Density and Occupancy of a Road

The flow of a road is the number of vehicles that pass a point in a given time, here an hour; its density is the number of vehicles on a given length of it. A detector in the roadway does not see the density, but it measures the occupancy, the share of the time a vehicle is over it, which rises with the density and with the length of the vehicles. The permanent counters of Paris publish, for each road section and each hour, the flow (`q`, vehicles an hour) and the occupancy (`k`, percent of the hour), mostly from loops in the roadway ([Ville de Paris (2026a)](#ref-VdP2026a)). Hall, Allen and Gunter studied the relation between flow and occupancy measured by loop detectors on freeways, and the shapes proposed for it ([Hall, Allen and Gunter (1986)](#ref-HAG1986a)).

## Greenshields' Study of Traffic Capacity

Greenshields measured the speeds of groups of 100 vehicles on two- and three-lane roads in Ohio by a photographic method, and found a free-moving speed of about 43 miles an hour that fell as the number of vehicles rose beyond 400 to 600 an hour ([Greenshields (1935)](#ref-Gre1935a)). From such measurements he related speed to density, and so flow, the product of the two, to density: flow rises with density at first, reaches a largest value, the capacity of the road, and falls as the road fills, to none when it is jammed. This relation of flow to density, or to occupancy, is the fundamental diagram of a road.

## The Triangular Fundamental Diagram

Daganzo's cell transmission model, a discrete form of the hydrodynamic theory of traffic flow, takes the flow as the least of three terms: the free-flow speed times the density, the capacity, and a backward wave speed times the density still free before the jam density ([Daganzo (1994)](#ref-Dag1994a)). Without a flat top, this is a triangle: flow rising in a straight line from the origin up to the critical density, where it reaches the capacity, and falling in a straight line beyond it to the jam density. The rising side is the uncongested branch, where vehicles move at the free speed; the falling side is the congested branch.

## How Traffic Flow Fits the Diagram

Traffic Flow fits a triangle to the hours of one road section, with the occupancy in place of the density, by least squares: for each candidate critical occupancy, on 200 points between the 5th and the 99th percentiles of the occupancy, it fits a line through the origin below it and a second line beyond it, joined at it, and keeps the candidate with the smallest sum of squared errors. The function `fundamental_diagram` of SmartRegions.jl returns the critical occupancy, the capacity (the flow of the triangle there), the slopes of the two sides, the occupancy at which the falling side reaches no flow, the root mean square error, and the share of the hours beyond the critical occupancy, the hours congested.

## Reading the Fitted Diagram of a Section

The capacity is that of the section as counted, over all its lanes, in vehicles an hour. The critical occupancy is where congestion starts: the hours beyond it carry less traffic, not more, as vehicles slow down. The congested hours scatter widely around the falling side, as Hall, Allen and Gunter found on freeways ([Hall, Allen and Gunter (1986)](#ref-HAG1986a)), so the jam occupancy, extrapolated from them, is less certain than the capacity. Each Month Fitted fits the diagram to each month on its own: a capacity that moves from month to month shows works, closed lanes or a detector out of order.

## Congested Hours by Hour of Day

Congested Hours gives the share of the hours beyond the critical occupancy at each hour of the day, on weekdays and at weekends, and Flow by Hour of Day the mean flow and occupancy at each hour. Together they show when a section reaches its capacity, and whether it does so in the morning, in the evening or through the day.

## References

<a id="ref-Dag1994a"></a>Daganzo, C. F. (1994). The cell transmission model: A dynamic representation of highway traffic consistent with the hydrodynamic theory. *Transportation Research Part B: Methodological*, 28(4), 269–287. [doi:10.1016/0191-2615(94)90002-7](https://doi.org/10.1016/0191-2615(94)90002-7)

<a id="ref-Gre1935a"></a>Greenshields, B. D. (1935). A Study of Traffic Capacity. *Highway Research Board Proceedings*. [trid.trb.org/view/120649](https://trid.trb.org/view/120649)

<a id="ref-HAG1986a"></a>Hall, F. L., Allen, B. L. and Gunter, M. A. (1986). Empirical analysis of freeway flow-density relationships. *Transportation Research Part A: General*, 20(3), 197–210. [doi:10.1016/0191-2607(86)90094-4](https://doi.org/10.1016/0191-2607(86)90094-4)

<a id="ref-VdP2026a"></a>Ville de Paris (2026a). Comptage routier - Données trafic issues des capteurs permanents. [opendata.paris.fr/explore/dataset/comptages-routiers-permanents](https://opendata.paris.fr/explore/dataset/comptages-routiers-permanents/)

## See Also
- [Signal Timing](signal-timing.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Factsheet](factsheet.md)
