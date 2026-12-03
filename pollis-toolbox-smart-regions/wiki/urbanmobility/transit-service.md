# Transit Service

## The GTFS Timetable of a Transit Agency

The General Transit Feed Specification, GTFS, is a set of text files that a transit agency publishes, usually as one .zip file: routes.txt with the routes and their mode (`route_type`: 0 tram, 1 metro, 2 rail, 3 bus and so on), trips.txt with the trips of each route, their direction and service, stop_times.txt with the time of each trip at each of its stops, stops.txt, and calendar.txt and calendar_dates.txt with the days each service runs ([MobilityData (2026a)](#ref-Mob2026a)). Times are counted from the start of the service day, so a trip after midnight can run past 24:00:00. The example of Public Transit is the timetable of Rome, which Roma Servizi per la Mobilità publishes as open data ([Roma Servizi per la Mobilità (2026)](#ref-RSM2026a)).

## GTFS as a Source of Transit Analysis

Wong examined how transit agencies fill the fields of GTFS, analysed the operations of one agency at the level of its stops, routes and system, and compared 50 large agencies of North America by scripts and database queries; he found GTFS an efficient source for the measures of transit service that planners use, against transcribing timetables by hand ([Wong (2013)](#ref-Won2013a)). Public Transit reads every file of a feed into DuckDB and computes such measures with SQL.

## How Public Transit Chooses the Day

A GTFS timetable runs different services on different days, and its calendar_dates.txt adds and removes days, for holidays and changes of timetable ([MobilityData (2026a)](#ref-Mob2026a)). With Service Date at weekday, Public Transit takes the first Tuesday, Wednesday or Thursday from today on which the timetable runs; at busiest, the day with the most trips; or a date given. Weekday, Saturday and Sunday sets the service of the next Wednesday, Saturday and Sunday side by side, mode by mode.

## Trips, Headways and Trip Times of a Route

For each route on the day, Public Transit counts its trips, its first departure and last arrival, and the trips that start in the Peak Hours. The peak headway is the minutes of the peak over the trips that start in it in the busier direction: the mean minutes between departures, which on a route with uneven departures hides longer gaps. The cycle of a route is the mean time of a trip at the peak in each direction, added: the time a vehicle takes to go out and come back, without its time waiting at the ends. Frequent Routes lists the routes that leave every 10 minutes or more often at the peak, and their share of the trips of the day.

## Vehicles a Timetable Needs

GTFS gives the times of each trip, but not which vehicle runs it, unless the agency fills the `block_id` of the trips ([MobilityData (2026a)](#ref-Mob2026a)). Public Transit counts, for each route, the most trips under way at once on the day: the least number of vehicles that can run its timetable if each starts a new trip as soon as it ends one, without the time vehicles wait at the ends or move between routes. The number of vehicles a route needs to run a given headway is its round-trip time over the headway, rounded up, which Ceder treats among the methods of setting frequencies and fleets ([Ceder (2016)](#ref-Ced2016a)). Fleet for a Target Headway applies it to the twenty busiest routes, with the cycle of each, beside the vehicles they use now.

## What Public Transit Does Not Measure

A timetable says how often vehicles run, not how many people ride them: GTFS has no passenger counts ([MobilityData (2026a)](#ref-Mob2026a)). The measures of Public Transit are those of the service offered, not of its use or of its punctuality, which the real-time feeds of an agency, where it publishes them, would show. The headways are those planned. A timetable given by its address is downloaded again each day, so that the day chosen is in the version the agency publishes now.

## References

<a id="ref-Ced2016a"></a>Ceder, A. (2016). *Public Transit Planning and Operation: Modeling, Practice and Behavior* (2nd ed.). Boca Raton: CRC Press. [doi:10.1201/b18689](https://doi.org/10.1201/b18689)

<a id="ref-Mob2026a"></a>MobilityData (2026a). GTFS Schedule Reference. [gtfs.org/documentation/schedule/reference](https://gtfs.org/documentation/schedule/reference/)

<a id="ref-RSM2026a"></a>Roma Servizi per la Mobilità (2026). Open data e controllo satellitare del trasporto pubblico (AVM). [romamobilita.it/it/tecnologie/open-data](https://romamobilita.it/it/tecnologie/open-data)

<a id="ref-Won2013a"></a>Wong, J. (2013). Leveraging the General Transit Feed Specification for Efficient Transit Analysis. *Transportation Research Record: Journal of the Transportation Research Board*, 2338(1), 11–19. [doi:10.3141/2338-02](https://doi.org/10.3141/2338-02)

## See Also
- [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Overview](overview.md) · [Factsheet](factsheet.md)
