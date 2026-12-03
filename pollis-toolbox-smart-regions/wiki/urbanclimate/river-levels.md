# River Levels

## The Environment Agency's Real-Time Flood Monitoring

The Environment Agency publishes, for England, the monitoring stations of river level, flow, tide and rainfall with their latest readings and the readings of recent weeks, and the flood alerts and warnings in force, updated every 15 minutes, under the Open Government Licence and without an account ([Environment Agency (2026b)](#ref-EA2026b)). For each station of river level it gives the scale of the levels: the typical range, the highest recent reading and the highest reading on record, with their dates.

## How River Levels Reads the Stations

The function `river_levels` of SmartRegions.jl reads the stations of river level within the Distance of the place given by its Longitude and Latitude, and their latest readings, and writes the table `levels`: the station, its label, river and town, its position, the qualifier of the measure, the unit, the time of the latest reading in UTC, the level, and the scale of the level. A station at a lock, a sluice or a barrier can measure the level on both sides, the Stage and the Downstream Stage, each with its own scale. Levels are in metres, above a local datum of the gauge, or in mAOD, metres above Ordnance Datum, as the Environment Agency gives them.

## The Typical Range of a River Level

The Environment Agency's typical range of a station runs from the level the river exceeds 95% of the time to the level it exceeds 5% of the time, on the record of the station ([Environment Agency (2026b)](#ref-EA2026b)). River Levels gives each level's place in that range, from 0% at its low end to 100% at its high end, below 0% under it and above 100% over it, and says whether the level is within, below or above the typical range, and, above it, whether it also exceeds the highest recent level. Levels Against Records gives the level now beside the highest recent reading and the highest on record, with their dates; Last Four Weeks draws the readings of the last 28 days of the station highest within its range, from the function `level_history`.

## Flood Alerts and Flood Warnings

The Environment Agency issues flood alerts and warnings for areas of England: a severity level of 1 is a Severe Flood Warning, 2 a Flood Warning, 3 a Flood Alert, and 4 a warning no longer in force ([Environment Agency (2026b)](#ref-EA2026b)). The function `flood_warnings` of SmartRegions.jl writes the table `floods`: the area, its county and river, the severity, its level, the time it was raised and the message. River Levels gives those within the Distance; Flood Warnings Around gives those within three times the Distance, with their messages.

## Readings of the Moment

River Levels reads the levels when it runs and keeps nothing; running it again gives the levels of a later moment. Readings Now gives the time of each station's latest reading and marks those older than two hours, which can come from a station whose readings are delayed or have stopped. Save Levels as CSV keeps the levels of the moment, in a file named by the time in UTC.

## References

<a id="ref-EA2026b"></a>Environment Agency (2026b). Real Time flood-monitoring API. [environment.data.gov.uk/flood-monitoring/doc/reference](https://environment.data.gov.uk/flood-monitoring/doc/reference)

## See Also
- [Overview](overview.md) · [Urban Runoff](urban-runoff.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
