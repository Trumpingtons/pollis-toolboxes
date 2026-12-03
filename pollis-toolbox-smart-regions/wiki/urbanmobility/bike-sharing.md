# Bike Sharing

## Bike-Sharing Systems and What Their Users Value

Fishman, Washington and Haworth reviewed the research on bike-sharing programmes, peer-reviewed and grey, and found several consistent themes: members place the greatest weight on convenience and value for money in their motivation to join and use them; members are more likely than non-members to own and use a bicycle of their own; and most trips by shared bike replace trips that would have been made on foot or by public transport, rather than by car ([Fishman, Washington and Haworth (2013)](#ref-FWH2013a)). In a docked system, convenience depends on finding a bike at the station where a trip starts and a free dock at the station where it ends.

## The GBFS Feed of a Bike-Sharing System

The General Bikeshare Feed Specification, GBFS, is how bike-sharing systems publish their state in real time, as JSON files ([MobilityData (2026b)](#ref-Mob2026b)). Its gbfs.json lists the other files of the feed: station_information gives each station's id, name, position and capacity, and station_status the bikes available at each station now, the free docks, whether it is renting and returning, and when it last reported. From version 3, the bikes available are counted as vehicles, and the bikes of each type, mechanical or electric, may be counted apart. The example of Bike Sharing is Vélib' Métropole, in Paris and the towns around it ([Syndicat Autolib' Vélib' Métropole (2026)](#ref-AVM2026a)).

## How Bike Sharing Reads the Stations

Bike Sharing reads gbfs.json, finds the addresses of station_information and station_status in it, and joins the two by station into the table `stations`: the name, longitude and latitude, capacity, bikes, electric bikes where the feed counts them, free docks, whether the station is renting and returning, and the time of its last report, in UTC. The function `gbfs_stations` of SmartRegions.jl reads versions 1, 2 and 3 of GBFS. Each read is kept in the folder gbfs, with the time of the download in the name of its files, so that later reads can be compared with earlier ones.

## Empty and Full Stations

A station with no bike cannot serve a trip that starts there, and a station with no free dock cannot take a bike back; Empty and Full Stations lists both, the largest first. Stations on a Map colours each station by its bikes over its bikes and free docks, from empty to full. The bikes and docks of a station change through the day, as trips move bikes from one part of a city to another; a single read of the feed is a picture of one moment.

## Changes Between Two Reads of the Feed

Change Since the First Download sets the bikes and free docks of each station now beside those of the first read of the feed kept in the folder that day, and lists the stations that changed most. Over a few hours of a weekday it shows where bikes leave from and where they gather. Two reads only show the net change at each station, not the trips that made it, which GBFS does not publish.

## Stations That Do Not Report

Station Check lists the stations that are not renting or not returning, those that have not reported for an hour or more, and those whose bikes and free docks add up to more than their capacity. The time of the last report is the `last_reported` of station_status ([MobilityData (2026b)](#ref-Mob2026b)): the bikes and docks of a station that has not reported for hours are those of its last report, which may no longer hold.

## References

<a id="ref-FWH2013a"></a>Fishman, E., Washington, S. and Haworth, N. (2013). Bike Share: A Synthesis of the Literature. *Transport Reviews*, 33(2), 148–165. [doi:10.1080/01441647.2013.775612](https://doi.org/10.1080/01441647.2013.775612)

<a id="ref-Mob2026b"></a>MobilityData (2026b). General Bikeshare Feed Specification (GBFS) Reference. [gbfs.org/documentation/reference](https://gbfs.org/documentation/reference/)

<a id="ref-AVM2026a"></a>Syndicat Autolib' Vélib' Métropole (2026). Vélib - Vélos et bornes - Disponibilité temps réel. [opendata.paris.fr/explore/dataset/velib-disponibilite-en-temps-reel](https://opendata.paris.fr/explore/dataset/velib-disponibilite-en-temps-reel/)

## See Also
- [Micromobility Routing](micromobility-routing.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Factsheet](factsheet.md)
