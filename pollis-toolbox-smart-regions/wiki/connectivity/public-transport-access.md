# Public Transport Access

## SDG Indicator 11.2.1

Indicator 11.2.1 of the Sustainable Development Goals is the proportion of the population that has convenient access to public transport, by sex, age and persons with disabilities, and UN-Habitat is its custodian ([United Nations Human Settlements Programme (2025)](#ref-UNH2025b)). Access is convenient when an officially recognised stop lies within a walking distance along the street network of 500 m from a reference point, such as a home, to a low-capacity system, such as a bus or Bus Rapid Transit, or 1 km to a high-capacity system, such as rail, metro or ferry. The tab Public Transport of the panel Rural Accessibility and Connectivity gives the share of the residents within the Walk of a stop served on a weekday.

## Frequent Service and Other Criteria

Besides the walking distance, the metadata of indicator 11.2.1 list further criteria of public transport that is convenient: accessible to all special-needs customers, with frequent service during peak travel times, and with stops that present a safe and comfortable station environment ([United Nations Human Settlements Programme (2025)](#ref-UNH2025b)). The tab Public Transport of Rural Accessibility and Connectivity counts a stop as served when it has the Departures a Day or more on the day, and the Next Step Access With More Service gives the share of the residents within the Walk of a stop with at least 1, 10, 20, 50 and 100 departures. The timetable says nothing of the other criteria.

## The Stops and Trips of a GTFS Timetable

The General Transit Feed Specification defines the files of a timetable: its agencies, stops, routes, trips, the times of each trip at each stop, and the calendars and calendar dates on which each service runs ([MobilityData (2026)](#ref-Mob2026a)). The functions `gtfs_feed` and `gtfs_day` of SmartRegions.jl read a timetable and the trips of a day, the first Tuesday, Wednesday or Thursday from today on which it runs, and `stop_departures` counts the departures of each stop that day and the routes that call there, a trip's last stop not being a departure. Stations and entrances are left out when the timetable marks them. The tab Public Transport of Rural Accessibility and Connectivity downloads the GTFS Timetable again each day, and the Next Step Trips Day by Day gives the trips of every day the timetable covers.

## Residents Near a Served Stop

The function `nearest_point` of SmartRegions.jl gives the metres from the centre of each cell of 100 m of the GHSL's population grid ([Schiavina, Freire and MacManus (2023)](#ref-SFM2023a)) to the nearest served stop, and `share_within` the residents within the Walk. The tab Public Transport of Rural Accessibility and Connectivity measures the distance in a straight line, not along the street network, so its share is an upper bound of the indicator's; it gives the share of all residents, of the residents of rural cells, and of those of the urban clusters of the Degree of Urbanisation ([Dijkstra et al. (2021)](#ref-DFFKM...2021a)).

## References

<a id="ref-DFFKM...2021a"></a>Dijkstra, L., Florczyk, A. J., Freire, S., Kemper, T., Melchiorri, M., Pesaresi, M. and Schiavina, M. (2021). Applying the Degree of Urbanisation to the Globe: A New Harmonised Definition Reveals a Different Picture of Global Urbanisation. *Journal of Urban Economics*, 125, 103312. [doi:10.1016/j.jue.2020.103312](https://doi.org/10.1016/j.jue.2020.103312)

<a id="ref-Mob2026a"></a>MobilityData (2026). GTFS Schedule Reference. [gtfs.org/documentation/schedule/reference](https://gtfs.org/documentation/schedule/reference/)

<a id="ref-SFM2023a"></a>Schiavina, M., Freire, S. and MacManus, K. (2023). GHS-POP R2023A - GHS population grid multitemporal (1975-2030). [doi:10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe](https://doi.org/10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe)

<a id="ref-UNH2025b"></a>United Nations Human Settlements Programme (2025). SDG indicator metadata: Indicator 11.2.1, Proportion of population that has convenient access to public transport, by sex, age and persons with disabilities. [unstats.un.org/sdgs/metadata/files/Metadata-11-02-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-11-02-01.pdf)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Rural Access Index](rural-access-index.md) · [Travel Time to Services](travel-time.md)
