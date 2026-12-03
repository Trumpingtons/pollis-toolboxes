# Bin Sensors

## Smart Bins in Waste Management

Anagnostopoulos and colleagues surveyed the models of waste management enabled by information and communication technology in smart cities, focusing on smart devices, such as sensors, as a key enabling technology, and reported the strengths and weaknesses of the models ([Anagnostopoulos et al. (2017)](#ref-AZKMA...2017a)). A smart bin that reports how full it is lets a council see which bins need emptying; the tab Bin Sensors of Smart Waste and Circular Economy reads the record of such bins and measures how often they were emptied, how full they were then, and how fast they filled.

## Wyndham City Council's Smart Bins

Wyndham City Council publishes the daily fill levels of the smart bins it installed in Werribee and Point Cook, Victoria, from June 2018 to May 2021, on data.gov.au under the Creative Commons Attribution 2.5 Australia licence: for each bin its serial number, description and position, its latest fullness of the day, its fullness threshold and the reason of its status, as GeoJSON ([Wyndham City Council (2023)](#ref-WCC2023a)). The function `wyndham_bins` of SmartRegions.jl downloads the file once into the folder smartwaste and writes the table `bins`: a row for each bin and day, with the bin's site, its stream, general waste or recycling, read from its description, its position, the fullness, from 0 to 10 as the data give it, the threshold at which the bin is reported full, and the reason, NOT_READY, FULLNESS or ALERT, as the data give them. When a bin has several readings on a day, the row keeps the fullest. Stream selects the general waste bins, the recycling bins or all of them.

## Collections Inferred from the Fullness

The data give the fullness of each bin once a day, not its collections. The function `bin_cycles` of SmartRegions.jl takes a collection to fall between two consecutive readings of a bin when its fullness falls. It follows that two collections between the same two readings count as one, and that a bin emptied and filled again to the same level, or higher, by its next reading is not seen to be emptied. For each bin, Bin Sensors gives the readings, the collections so inferred, the mean days between collections (the days from the first collection to the last, divided by the collections less one), the mean fullness of the last reading before a collection, and the share of the readings at or above the bin's threshold.

## How Fast a Bin Fills

Between two consecutive readings without a collection, the fullness of a bin stays or rises. The function `bin_cycles` gives the rise a day of a bin: the sum of the rises over all such pairs of readings, divided by the days they span. Pairs separated by a collection are left out, since the fullness before a collection says nothing of the filling after it; a bin read at the top of the scale on two days running adds no rise, though it may have overflowed. General and Recycling sets the days between collections and the rise a day of the two bins of each site side by side.

## The Fullness of a Bin When It Was Emptied

A bin emptied below its threshold was collected before it reported itself full; a bin emptied at the top of the scale may have been full for some time. Fullness When Emptied classes each collection by the fullness of the last reading before it: below the bin's threshold, at the threshold or above it but below 10, or at 10, for the general waste and the recycling bins. Since the readings are daily, the last reading before a collection can be up to a day older than the collection itself.

## The Days of the Week

Day of the Week draws the mean fullness of the bins on each day of the week and the share of the collections inferred on each, the collection dated by the first reading after it. Fullness Through a Month draws the daily fullness of the bins of one site through a month, with their thresholds, so that the rise of each bin and its falls at the collections can be seen; the site and the month are set in the code of the Next Step.

## References

<a id="ref-AZKMA...2017a"></a>Anagnostopoulos, T., Zaslavsky, A., Kolomvatsos, K., Medvedev, A., Amirian, P., Morley, J. and Hadjieftymiades, S. (2017). Challenges and Opportunities of Waste Management in IoT-Enabled Smart Cities: A Survey. *IEEE Transactions on Sustainable Computing*, 2(3), 275–289. [doi:10.1109/TSUSC.2017.2691049](https://doi.org/10.1109/TSUSC.2017.2691049)

<a id="ref-WCC2023a"></a>Wyndham City Council (2023). Wyndham Smart Bin Daily Fill level. [data.gov.au/data/dataset/wyndham-smart-bin-fill-level-historical](https://data.gov.au/data/dataset/wyndham-smart-bin-fill-level-historical)

## See Also
- [Overview](overview.md) · [Collection Rounds](collection-rounds.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
