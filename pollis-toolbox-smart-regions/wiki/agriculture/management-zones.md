# Management Zones

## Zones Within a Field

Site-specific crop management needs areas within fields to which management can be tailored, called management zones, and quick, automated ways to create them and to decide how many to create ([Fridgen et al. (2004)](#ref-FKSDW...2004a)). Management zones are among the topics of precision agriculture that Zhang, Wang and Wang reviewed ([Zhang, Wang and Wang (2002)](#ref-ZWW2002a)). The tab Management Zones of Precision Agriculture divides a field into zones by the vigour of its cells of 10 m through a season, as Sentinel-2 saw it.

## Fuzzy C-Means

Fuzzy c-means is a clustering algorithm in which each observation belongs to each of c clusters with a membership between 0 and 1, the memberships of an observation summing to 1, and the centres of the clusters are found with the memberships by minimising a weighted sum of squared distances, with a weighting exponent that sets how fuzzy the clusters are ([Bezdek, Ehrlich and Full (1984)](#ref-BEF1984a); [Bezdek (1981)](#ref-Bez1981a)). The function `fuzzy_zones` of SmartRegions.jl implements it, with the weighting exponent 2 by default, starting from rows taken farthest first. The tab Management Zones of Precision Agriculture gives each cell the zone of its largest membership.

## Fuzzy C-Means for Management Zones

Fridgen and colleagues built Management Zone Analyst on fuzzy c-means, an unsupervised classification that assigns the information of a field into like classes, or potential management zones, run for a range of numbers of clusters at once, so that the user can evaluate how many zones to use ([Fridgen et al. (2004)](#ref-FKSDW...2004a)). They clustered soil electrical conductivity, slope and elevation. The tab Management Zones of Precision Agriculture clusters instead the NDVI of each cell at every clear date of the season, a series of the vigour of the crop ([Tucker (1979)](#ref-Tuc1979a)), for 2 to 6 zones.

## The Variables Clustered

The tab Management Zones of Precision Agriculture keeps the cells clear on every date, so each cell has an NDVI at every date, and standardises each date to mean 0 and standard deviation 1 over the cells, so that a date on which the NDVI varied much across the field does not outweigh the others. A cell of the zone of higher vigour is one whose NDVI stood above the field's on most dates. The zones are numbered from the lowest mean of their centre to the highest, so that zone 1 has the lowest vigour.

## How Many Zones

Management Zone Analyst gives two performance indices, the fuzziness performance index and the normalised classification entropy, to aid in deciding how many clusters are most appropriate; for the two fields of its examples the two indices sometimes pointed to different numbers of zones ([Fridgen et al. (2004)](#ref-FKSDW...2004a)). Bezdek defined two measures of how fuzzy a partition is, the partition coefficient and the partition entropy ([Bezdek (1981)](#ref-Bez1981a)). The tab Management Zones of Precision Agriculture gives both for 2 to 6 zones, rescaled to run from 0, when each cell is wholly in one zone, to 1, when its membership is shared equally among the zones: the column sharing comes from the partition coefficient and the column entropy from the partition entropy. A number of zones at which both are low divides the field into zones whose cells belong clearly to one of them.

## Cells Between Zones

A cell whose largest membership is little above that of another zone lies between the two. The Next Step Cells Between Zones of Management Zones in Precision Agriculture counts, in each zone, the cells whose largest membership is below 0.5 and below 0.7, and the cells left out because they were not clear on every date. Many cells between zones mean that the field varies gradually rather than in distinct parts.

## Zones Through the Season

A zone found from a whole season may differ from its neighbours on some dates and not on others. The Next Step Zones Through the Season of Management Zones in Precision Agriculture draws the mean NDVI of each zone at every clear date, and the Zone Map shows the zone of each cell with its membership; Save the Zones writes them as a GeoJSON file of the cells of 10 m.

## References

<a id="ref-Bez1981a"></a>Bezdek, J. C. (1981). *Pattern Recognition with Fuzzy Objective Function Algorithms*. Springer. [doi:10.1007/978-1-4757-0450-1](https://doi.org/10.1007/978-1-4757-0450-1)

<a id="ref-BEF1984a"></a>Bezdek, J. C., Ehrlich, R. and Full, W. (1984). FCM: The fuzzy c-means clustering algorithm. *Computers &amp; Geosciences*, 10(2-3), 191–203. [doi:10.1016/0098-3004(84)90020-7](https://doi.org/10.1016/0098-3004(84)90020-7)

<a id="ref-FKSDW...2004a"></a>Fridgen, J. J., Kitchen, N. R., Sudduth, K. A., Drummond, S. T., Wiebold, W. J. and Fraisse, C. W. (2004). Management Zone Analyst (MZA). *Agronomy Journal*, 96(1), 100–108. [doi:10.2134/agronj2004.0100](https://doi.org/10.2134/agronj2004.0100)

<a id="ref-Tuc1979a"></a>Tucker, C. J. (1979). Red and photographic infrared linear combinations for monitoring vegetation. *Remote Sensing of Environment*, 8(2), 127––150. [doi:10.1016/0034-4257(79)90013-0](https://doi.org/10.1016/0034-4257(79)90013-0)

<a id="ref-ZWW2002a"></a>Zhang, N., Wang, M. and Wang, N. (2002). Precision agriculture—a worldwide overview. *Computers and Electronics in Agriculture*, 36(2-3), 113–132. [doi:10.1016/s0168-1699(02)00096-0](https://doi.org/10.1016/s0168-1699(02)00096-0)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Vegetation Indices](vegetation-indices.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
