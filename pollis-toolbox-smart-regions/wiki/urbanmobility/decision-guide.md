# Urban Mobility and Traffic — Decision Guide

## Which Tab of Urban Mobility and Traffic

| Need | Tab |
|---|---|
| How much traffic a road carries before it congests, and how often it congests | Traffic Flow |
| Fixed-time signal settings for a junction, and how close it is to its capacity | Signal Timing |
| How often each route of a timetable runs, how long its trips take, and how many vehicles it needs | Public Transit |
| Where the bikes and free docks of a bike-sharing system are now, and which stations are empty or full | Bike Sharing |
| How long a trip takes by shared bike, door to door, against walking | Micromobility Routing |

The tabs may use different cities: Traffic Flow and Signal Timing the counters of Paris, Public Transit any GTFS timetable, Bike Sharing and Micromobility Routing any GBFS feed. Each needs no account or key.

## Which Road Section or Junction of Paris

The counters of Paris cover more than 3,000 road sections, from the Boulevard Périphérique to side streets ([Ville de Paris (2026a)](#ref-VdP2026a); [Ville de Paris (2026b)](#ref-VdP2026b)). For Traffic Flow, a section that congests on some hours and not others gives both sides of the fundamental diagram; Sections with Counters lists the sections with the largest flows among those counted most of the time. For Signal Timing, a junction where three sections or more end gives a junction to time; Junctions with Counters lists them, with their names. A junction whose approaches are not all counted gives timings for those counted only.

## How Many Days of Counts

The city keeps thirteen months of hourly counts ([Ville de Paris (2026a)](#ref-VdP2026a)). Ninety days give some 2,000 hours to a section counted throughout, enough for the diagram and for the mean flow of each hour of the weekdays; a longer period mixes seasons and holidays, which Each Month Fitted separates; a shorter one may follow a single event or works.

## Which Hour for Signal Timing

Most Critical Hour times the junction for the hour of the weekdays with the highest critical flow ratio, the one that needs the longest cycle by Webster's method ([Webster (1958)](#ref-Web1958a)). The morning and evening hours time it for one peak; Timings by Hour gives the timings of every hour, for a plan that changes through the day. The lanes, the Saturation Flow a Lane and the Lost Time a Phase are the assumptions the timings depend on most: Webster put the lost time at about 2 seconds a phase, plus any all-red period.

## Which GTFS Feed and Day

Public Transit reads any GTFS timetable, by its address or as a .zip file or folder of one's own ([MobilityData (2026a)](#ref-Mob2026a)); the example is Rome's ([Roma Servizi per la Mobilità (2026)](#ref-RSM2026a)). A Tuesday, Wednesday or Thursday, the default, shows the service of a usual weekday; busiest, the day with the most trips; a date, a particular day, such as a holiday. The Peak Hours set the headways and the cycles from which Fleet for a Target Headway plans.

## Which GBFS Feed

Bike Sharing and Micromobility Routing read any bike-sharing system that publishes a GBFS feed, by the address of its gbfs.json, in version 1, 2 or 3 ([MobilityData (2026b)](#ref-Mob2026b)); the example is Vélib' Métropole ([Syndicat Autolib' Vélib' Métropole (2026)](#ref-AVM2026a)). A feed of dockless vehicles without stations has no station_information, and these tabs, which work with stations, do not read it.

## References

<a id="ref-Mob2026a"></a>MobilityData (2026a). GTFS Schedule Reference. [gtfs.org/documentation/schedule/reference](https://gtfs.org/documentation/schedule/reference/)

<a id="ref-Mob2026b"></a>MobilityData (2026b). General Bikeshare Feed Specification (GBFS) Reference. [gbfs.org/documentation/reference](https://gbfs.org/documentation/reference/)

<a id="ref-RSM2026a"></a>Roma Servizi per la Mobilità (2026). Open data e controllo satellitare del trasporto pubblico (AVM). [romamobilita.it/it/tecnologie/open-data](https://romamobilita.it/it/tecnologie/open-data)

<a id="ref-AVM2026a"></a>Syndicat Autolib' Vélib' Métropole (2026). Vélib - Vélos et bornes - Disponibilité temps réel. [opendata.paris.fr/explore/dataset/velib-disponibilite-en-temps-reel](https://opendata.paris.fr/explore/dataset/velib-disponibilite-en-temps-reel/)

<a id="ref-VdP2026a"></a>Ville de Paris (2026a). Comptage routier - Données trafic issues des capteurs permanents. [opendata.paris.fr/explore/dataset/comptages-routiers-permanents](https://opendata.paris.fr/explore/dataset/comptages-routiers-permanents/)

<a id="ref-VdP2026b"></a>Ville de Paris (2026b). Comptage routier - Référentiel géographique. [opendata.paris.fr/explore/dataset/referentiel-comptages-routiers](https://opendata.paris.fr/explore/dataset/referentiel-comptages-routiers/)

<a id="ref-Web1958a"></a>Webster, F. V. (1958). *Traffic Signal Settings*. Road Research Technical Paper 39, Road Research Laboratory. London: Her Majesty's Stationery Office. [trid.trb.org/view/113579](https://trid.trb.org/view/113579)

## See Also
- [Overview](overview.md) · [Fundamental Diagram](fundamental-diagram.md) · [Signal Timing](signal-timing.md) · [Transit Service](transit-service.md) · [Bike Sharing](bike-sharing.md) · [Micromobility Routing](micromobility-routing.md) · [Factsheet](factsheet.md)
