# Urban Mobility and Traffic — Diagnostics

## Hours Without Counts at a Road Section of Paris

The permanent counters of Paris leave out the hours without a count, and a detector out of order may report a flow with no occupancy, or no flow at all ([Ville de Paris (2026a)](#ref-VdP2026a)). Hours Counted gives, for the section of Traffic Flow or each approach of Signal Timing, the hours counted of those of the period, the hours with no flow or with a flow but no occupancy, and the weeks with fewer than 120 of their 168 hours. A section counted in few hours fits a less certain diagram; Sections with Counters lists those counted in at least 80% of the hours, to choose another.

## A Fundamental Diagram That Does Not Fit

A fit with a large root mean square error, or a critical occupancy near either end of the range searched, shows hours that do not follow one triangle: a section whose lanes changed during the period, a detector that drifted, or a section that never congests, whose hours all lie on the rising side. Each Month Fitted shows whether the capacity and the critical occupancy hold from month to month. The congested hours scatter more than the uncongested ones, as Hall, Allen and Gunter found on freeways ([Hall, Allen and Gunter (1986)](#ref-HAG1986a)).

## Lanes Not Tagged in OpenStreetMap

Signal Timing reads the lanes of each approach from the nearest way of OpenStreetMap with a highway tag ([OpenStreetMap Wiki contributors (2026)](#ref-OSMWC2026c)). A way without a lane tag counts as one lane, a two-way way without `lanes:forward` and `lanes:backward` as half its lanes, and the nearest way may be a side street rather than the road of the approach. Lanes and Saturation gives, for each approach, the way its lanes come from, its name beside that of the section, the lanes and the saturation flow; when they are wrong, give the Lanes yourself, one number for each approach in the order of their bearings.

## A Junction Beyond Its Capacity

When the critical flow ratio Y reaches 1, no cycle can serve the flows by Webster's method ([Webster (1958)](#ref-Web1958a)): the tab says so, and the delays of the critical approaches are infinite. Before concluding that the junction is overloaded, check the lanes and the Saturation Flow a Lane, since one lane too few doubles the flow ratio of an approach, and the phases: approaches on the same axis share a phase, which a junction with turning phases does not. Reserve Capacity below zero means the junction is beyond a degree of saturation of 0.9 at the hour.

## A Timetable That Does Not Run on the Day

A GTFS timetable covers a range of days, and calendar_dates.txt may remove some ([MobilityData (2026a)](#ref-Mob2026a)). Timetable Check gives the days the timetable covers, the trips without stop times or with times out of order, and the routes with no trip on the day of the tab. A date outside the days covered gives no trips; weekday and busiest always choose a day the timetable runs.

## Stations That Do Not Report

The bikes and free docks of a station are those of its last report ([MobilityData (2026b)](#ref-Mob2026b)). Station Check lists the stations not renting or not returning, those that have not reported for an hour or more, and those whose bikes and free docks exceed their capacity. Micromobility Routing leaves out the stations not renting or not returning, but not those whose report is old.

## Points Far From the Street Network

Micromobility Routing snaps the Origin, the Destination and the two stations to the nearest nodes of the networks of walking and cycling, and does not count the distance to them. Snapping Distances gives it for each; a distance of more than a few tens of metres shows a point in a square, a park or a building, or a box of streets too small around the points.

## Overpass API Busy

The public servers of the Overpass API limit the queries they serve and may answer that they are busy. SmartRegions.jl retries with a growing wait; the ways around a junction and the streets of a trip are kept in the folder urbanmobility once read, so a later run over the same place makes no query.

## References

<a id="ref-HAG1986a"></a>Hall, F. L., Allen, B. L. and Gunter, M. A. (1986). Empirical analysis of freeway flow-density relationships. *Transportation Research Part A: General*, 20(3), 197–210. [doi:10.1016/0191-2607(86)90094-4](https://doi.org/10.1016/0191-2607(86)90094-4)

<a id="ref-Mob2026a"></a>MobilityData (2026a). GTFS Schedule Reference. [gtfs.org/documentation/schedule/reference](https://gtfs.org/documentation/schedule/reference/)

<a id="ref-Mob2026b"></a>MobilityData (2026b). General Bikeshare Feed Specification (GBFS) Reference. [gbfs.org/documentation/reference](https://gbfs.org/documentation/reference/)

<a id="ref-OSMWC2026c"></a>OpenStreetMap Wiki contributors (2026). Tags. [wiki.openstreetmap.org/wiki/Tags](https://wiki.openstreetmap.org/wiki/Tags)

<a id="ref-VdP2026a"></a>Ville de Paris (2026a). Comptage routier - Données trafic issues des capteurs permanents. [opendata.paris.fr/explore/dataset/comptages-routiers-permanents](https://opendata.paris.fr/explore/dataset/comptages-routiers-permanents/)

<a id="ref-Web1958a"></a>Webster, F. V. (1958). *Traffic Signal Settings*. Road Research Technical Paper 39, Road Research Laboratory. London: Her Majesty's Stationery Office. [trid.trb.org/view/113579](https://trid.trb.org/view/113579)

## See Also
- [Fundamental Diagram](fundamental-diagram.md) · [Signal Timing](signal-timing.md) · [Transit Service](transit-service.md) · [Bike Sharing](bike-sharing.md) · [Micromobility Routing](micromobility-routing.md) · [Factsheet](factsheet.md)
