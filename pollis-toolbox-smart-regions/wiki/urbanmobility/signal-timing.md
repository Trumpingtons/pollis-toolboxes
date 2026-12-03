# Signal Timing

## Saturation Flow, Lost Time and Flow Ratios

Webster defined the saturation flow of an approach to a signalised junction from what happens when its green starts: a certain time passes while vehicles accelerate to normal running speed, and after a few seconds the queue discharges at a more or less constant rate, the saturation flow ([Webster (1958)](#ref-Web1958a)). The time of each phase in which no vehicle crosses, at the start of the green and at the end of the amber, is lost; Webster put it at about 2 seconds a phase, plus any all-red period. The flow ratio y of an approach is its flow over its saturation flow, and the critical ratio Y of the junction is the sum, over the phases, of the largest y of each phase.

## Webster's Optimum Cycle and the Greens

Webster used a computer simulation of a signalised junction to find formulas for the delay of the vehicles, the cycle and the greens ([Webster (1958)](#ref-Web1958a)). The cycle that minimises the overall delay is C₀ = (1.5 L + 5) / (1 − Y) seconds, L being the total lost time of a cycle, and the green left after the lost time is shared among the phases in proportion to the largest y of each. When Y reaches 1, no cycle can serve the flows. Webster's mean delay of a vehicle on an approach, with random arrivals, has three terms: a uniform delay, from the red, a random delay, which grows without limit as the degree of saturation x, the flow over the flow the green can serve, approaches 1, and a correction found by simulation.

## How Signal Timing Builds the Junction

Signal Timing takes as the approaches of a junction the road sections of the counters of Paris that end at it, with the bearing of each as it reaches the junction ([Ville de Paris (2026b)](#ref-VdP2026b)). Approaches on the same axis, within 45 degrees of each other or of the opposite direction, share a phase, so a crossing of two roads has two phases. The lanes of each approach come from the way of OpenStreetMap with a highway tag nearest the middle of the section, read with the Overpass API: its `lanes`, or `lanes:forward` and `lanes:backward` on a two-way street, less its bus lanes, `lanes:bus` or `lanes:psv` ([OpenStreetMap Wiki contributors (2026a)](#ref-OSMWC2026b); [OpenStreetMap Wiki contributors (2026b)](#ref-OSMWC2026c)). A two-way way without `lanes:forward` gets half its lanes, and a way without any lane tag one lane. The saturation flow of an approach is its lanes times the Saturation Flow a Lane.

## How Signal Timing Chooses the Hour

The flows of Signal Timing are the mean flows of each approach at one hour of the weekdays of the period counted ([Ville de Paris (2026a)](#ref-VdP2026a)). With Hour at Most Critical Hour, it is the hour with the highest critical ratio Y, the hour that needs the longest cycle; it need not be the hour with the most vehicles, since a heavy flow on an approach with many lanes may load the junction less than a lighter flow on an approach with one. Timings by Hour gives the cycle, Y and the largest degree of saturation of every hour from 6:00 to 22:00, so the timings of one hour can be read against the rest of the day.

## Reserve Capacity of a Signalised Junction

Allsop defined the capacity of a signalised junction by the largest factor by which all its flows can be multiplied while the signals, with settings chosen for them, keep every degree of saturation within a limit ([Allsop (1972)](#ref-All1972a)); the reserve capacity is that factor less one, as a percentage. Reserve Capacity gives it for the cycle of the tab, with 0.9 as the limit of the degree of saturation of the critical approach of each phase: a negative value means the junction is already beyond that limit at the hour. It also gives the mean delay over all the vehicles of the hour.

## What Webster's Method Leaves Out

The Ville de Paris does not publish its signal plans, so the timings of Signal Timing are those Webster's method gives for the counts, not those the city runs. Webster's settings are for an isolated junction under fixed-time control, with greens from the flows of vehicles alone: they do not give the minimum green that pedestrians need to cross, the phases of turning traffic or of buses, nor the offsets that coordinate a junction with its neighbours. A count of the sections that end at a junction is a count of all the vehicles arriving, whatever their turn, and some sections near a junction have no counter. The Cycle Limits keep the cycle within bounds; when Webster's optimum falls outside them, the tab says so.

## References

<a id="ref-All1972a"></a>Allsop, R. E. (1972). Estimating the traffic capacity of a signalized road junction. *Transportation Research*, 6(3), 245–255. [doi:10.1016/0041-1647(72)90017-2](https://doi.org/10.1016/0041-1647(72)90017-2)

<a id="ref-OSMWC2026b"></a>OpenStreetMap Wiki contributors (2026a). Overpass API/Overpass QL. [wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)

<a id="ref-OSMWC2026c"></a>OpenStreetMap Wiki contributors (2026b). Tags. [wiki.openstreetmap.org/wiki/Tags](https://wiki.openstreetmap.org/wiki/Tags)

<a id="ref-VdP2026a"></a>Ville de Paris (2026a). Comptage routier - Données trafic issues des capteurs permanents. [opendata.paris.fr/explore/dataset/comptages-routiers-permanents](https://opendata.paris.fr/explore/dataset/comptages-routiers-permanents/)

<a id="ref-VdP2026b"></a>Ville de Paris (2026b). Comptage routier - Référentiel géographique. [opendata.paris.fr/explore/dataset/referentiel-comptages-routiers](https://opendata.paris.fr/explore/dataset/referentiel-comptages-routiers/)

<a id="ref-Web1958a"></a>Webster, F. V. (1958). *Traffic Signal Settings*. Road Research Technical Paper 39, Road Research Laboratory. London: Her Majesty's Stationery Office. [trid.trb.org/view/113579](https://trid.trb.org/view/113579)

## See Also
- [Fundamental Diagram](fundamental-diagram.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Factsheet](factsheet.md)
