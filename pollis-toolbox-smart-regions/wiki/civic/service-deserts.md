# Service Deserts

## Spatial Equity of Public Services

Talen and Anselin took a spatial analytical perspective to evaluate how the method of measuring accessibility affects whether the distribution of urban public services, public playgrounds in their study, is judged equitable ([Talen and Anselin (1998)](#ref-TA1998a)). The tab Service Deserts of Access to Public Services and Citizen Engagement measures the access of the census tracts of a county of the United States to a public service by their distance to its nearest place, and sets it beside their income.

## Parks, Income and Environmental Justice

Wolch, Byrne and Newell reviewed research on urban green space, public health and environmental justice: the uneven access to green space of neighbourhoods by income and ethnicity, its benefits for health, and the risk that new green space displaces the residents it was meant to serve ([Wolch, Byrne and Newell (2014)](#ref-WBN2014a)). The tab Service Deserts of Access to Public Services and Citizen Engagement reads the parks of OpenStreetMap, the features tagged leisure=park, through the Overpass API ([OpenStreetMap Wiki contributors (2026)](#ref-OSMWC2026b)).

## Walking Distance to Bus Stops

El-Geneidy and colleagues analysed the walking distances of transit users to bus and rail stops in Montreal, and used service areas that vary by mode and trip, in place of a single walking distance, to find redundancies and gaps in transit service ([El-Geneidy et al. (2014)](#ref-EGWTS2014a)). The tab Service Deserts of Access to Public Services and Citizen Engagement reads the bus stops of OpenStreetMap, the nodes tagged highway=bus_stop, and the Walk Distance sets the single distance beyond which a tract counts as a desert; the Next Step Deserts by Distance gives the results at 400, 800 and 1,200 m.

## Census Tracts, Income and People

The TIGERweb services of the United States Census Bureau give the boundaries of census tracts with their codes, land areas and internal points ([United States Census Bureau (2026b)](#ref-USCB2026b)), and the table-based summary files of the American Community Survey give, for every geography, tables such as B19013, median household income, and B01003, total population ([United States Census Bureau (2026c)](#ref-USCB2026c)). The functions `us_tracts` and `acs_table` of SmartRegions.jl read them without an API key. The tab Service Deserts of Access to Public Services and Citizen Engagement measures the distance from each tract's internal point to the nearest service, in metres of the UTM zone of the county, and ranks the tracts with an income estimate and people into five quintiles of equal numbers of tracts by income.

## The Concentration Index

Wagstaff, Paci and van Doorslaer compared measures of inequality in health between socioeconomic groups, among them the concentration index ([Wagstaff, Paci and van Doorslaer (1991)](#ref-WPV1991a)), and Kakwani, Wagstaff and van Doorslaer computed it as twice the covariance between the outcome and the fractional rank in the distribution of income, divided by the mean outcome, with its standard error ([Kakwani, Wagstaff and van Doorslaer (1997)](#ref-KWV1997a)). The function `concentration_index` of SmartRegions.jl computes it with the tracts weighted by their people. Applied to the distance to a service, a negative index means that the distance is concentrated among the poorer tracts, a positive index among the richer, and 0 that it is spread evenly over incomes.

## The Concentration Curve

The concentration curve plots the cumulative share of the outcome against the cumulative share of the people ranked by income, and the concentration index is twice the area between it and the diagonal ([Kakwani, Wagstaff and van Doorslaer (1997)](#ref-KWV1997a)). The Next Step Concentration Curve of Service Deserts gives the cumulative share of the distance at each tenth of the people, the poorest first: above the diagonal, the poorer people bear more of the distance.

## References

<a id="ref-EGWTS2014a"></a>El-Geneidy, A., Grimsrud, M., Wasfi, R., Tétreault, P. and Surprenant-Legault, J. (2014). New evidence on walking distances to transit stops: identifying redundancies and gaps using variable service areas. *Transportation*, 41(1), 193–210. [doi:10.1007/s11116-013-9508-z](https://doi.org/10.1007/s11116-013-9508-z)

<a id="ref-KWV1997a"></a>Kakwani, N., Wagstaff, A. and van Doorslaer, E. (1997). Socioeconomic inequalities in health: Measurement, computation, and statistical inference. *Journal of Econometrics*, 77(1), 87–103. [doi:10.1016/S0304-4076(96)01807-6](https://doi.org/10.1016/S0304-4076(96)01807-6)

<a id="ref-OSMWC2026b"></a>OpenStreetMap Wiki contributors (2026). Overpass API/Overpass QL. [wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)

<a id="ref-TA1998a"></a>Talen, E. and Anselin, L. (1998). Assessing Spatial Equity: An Evaluation of Measures of Accessibility to Public Playgrounds. *Environment and Planning A: Economy and Space*, 30(4), 595–613. [doi:10.1068/a300595](https://doi.org/10.1068/a300595)

<a id="ref-USCB2026b"></a>United States Census Bureau (2026b). TIGERweb REST Services. [tigerweb.geo.census.gov/tigerwebmain/TIGERweb_restmapservice.html](https://tigerweb.geo.census.gov/tigerwebmain/TIGERweb_restmapservice.html)

<a id="ref-USCB2026c"></a>United States Census Bureau (2026c). American Community Survey 5-Year Table-Based Summary File. [www.census.gov/programs-surveys/acs/data/summary-file.html](https://www.census.gov/programs-surveys/acs/data/summary-file.html)

<a id="ref-WPV1991a"></a>Wagstaff, A., Paci, P. and van Doorslaer, E. (1991). On the measurement of inequalities in health. *Social Science & Medicine*, 33(5), 545–557. [doi:10.1016/0277-9536(91)90212-U](https://doi.org/10.1016/0277-9536(91)90212-U)

<a id="ref-WBN2014a"></a>Wolch, J. R., Byrne, J. and Newell, J. P. (2014). Urban green space, public health, and environmental justice: The challenge of making cities ‘just green enough’. *Landscape and Urban Planning*, 125, 234–244. [doi:10.1016/j.landurbplan.2014.01.017](https://doi.org/10.1016/j.landurbplan.2014.01.017)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
