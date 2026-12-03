# Waste Tonnage

## New York City's Monthly Tonnage

New York City's Department of Sanitation publishes, on NYC Open Data, the monthly tonnage it collects from residences and institutions, by borough and community district, since 1990: refuse, paper, metal, glass and plastic, and residential, school, leaf, Christmas tree and other organics, as CSV or JSON without an account ([New York City Department of Sanitation (2026)](#ref-NYCDS2026a)). The tab Waste Tonnage of Smart Waste and Circular Economy reads them to show how much each stream a community district sets out, through the years and the seasons, beside the city.

## How Waste Tonnage Reads the Data

The function `dsny_tonnage` of SmartRegions.jl downloads the whole table once a day into the folder smartwaste, removes the file of an earlier day, and writes the table `tonnage`: a row for each month and community district, with the month as its first day, the borough, the district, written as the borough and the number of the community district, such as Brooklyn 06, and the tons of refuse, paper, MGP, residential organics, school organics, leaves, Christmas trees and other organics. Waste Tonnage writes from it the table `streams`, with four streams: refuse, paper, MGP, and organics, the sum of the five kinds of organics, a missing value counted as no tons. Districts lists the community districts.

## The Streams of the Collections

The streams of Waste Tonnage are those of the Department of Sanitation's data ([New York City Department of Sanitation (2026)](#ref-NYCDS2026a)): refuse; paper; MGP, which is metal, glass and plastic; and organics. Waste Tonnage gives, for each year from the From Year, the months reported and the tons of each stream in the District, and the share of the tons collected that is paper, MGP or organics, which it calls the share diverted, for the District and for the whole city. Month by Month draws the tons of the four streams of the District each month, stacked.

## Districts, Boroughs and Seasons

Districts gives every community district of the city with the tons it set out in the last full year of the data and its share diverted, the highest first. Boroughs gives the share diverted of each of the five boroughs each year from the From Year. Seasons gives the mean tons of each stream that the District set out in each month of the year, from the From Year. Save Tonnage as CSV writes the monthly tons of the District's streams to the folder smartwaste.

## Tonnage and Population

The tonnage of Waste Tonnage is the tonnage collected by the Department of Sanitation from residences and institutions ([New York City Department of Sanitation (2026)](#ref-NYCDS2026a)), not the waste generated in a district, and it is not divided by the population of the district: the tons of two districts compare their totals, while the share diverted, a ratio, compares districts of different sizes. Waste Tonnage gives the last month of the data, and Months Reported lists the months of the District without a row or with no tons of a stream.

## References

<a id="ref-NYCDS2026a"></a>New York City Department of Sanitation (2026). DSNY Monthly Tonnage Data. [data.cityofnewyork.us/City-Government/DSNY-Monthly-Tonnage-Data/ebb7-mvp5](https://data.cityofnewyork.us/City-Government/DSNY-Monthly-Tonnage-Data/ebb7-mvp5)

## See Also
- [Overview](overview.md) · [Municipal Waste](municipal-waste.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
