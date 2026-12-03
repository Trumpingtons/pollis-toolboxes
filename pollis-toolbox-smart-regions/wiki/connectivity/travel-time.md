# Travel Time to Services

## Accessibility as Travel Time

Poor access to the opportunities and services of urban centres, a function of distance, transport infrastructure and the spatial distribution of cities, is a major barrier to improved livelihoods; Weiss et al. mapped the travel time to cities in 2015 on cells of about 1 km by integrating ten global surfaces of the factors that affect the speed of movement, and found 50.9% of the people of low-income settings within an hour of a city, against 90.7% in high-income settings ([Weiss et al. (2018)](#ref-WNGTP...2018a)). The tab Travel Time to Services of the panel Rural Accessibility and Connectivity measures accessibility the same way, as the minutes from where people live to the nearest service, by the roads of OpenStreetMap.

## Travel Time to Healthcare

Weiss et al. compiled facility locations from OpenStreetMap, Google Maps and academic sources and mapped the travel time to healthcare with and without motorised transport: 8.9% of the world's population cannot reach healthcare within one hour with motorised transport, and 43.3% cannot reach a facility on foot within one hour ([Weiss et al. (2020)](#ref-WNVGB...2020a)). The tab Travel Time to Services of Rural Accessibility and Connectivity gives the minutes by car to a doctor, counting as a doctor a node, way or relation of OpenStreetMap tagged amenity=doctors, amenity=clinic or amenity=hospital, and to a pharmacy (amenity=pharmacy), a school (amenity=school) and a supermarket (shop=supermarket).

## Services From OpenStreetMap

OpenStreetMap is a map of the world made by volunteers ([Haklay and Weber (2008)](#ref-HW2008a)), and the Overpass API is a database engine to query its data ([Olbricht (2026)](#ref-Olb2026a)), with the query language Overpass QL ([OpenStreetMap Wiki contributors (2026)](#ref-OSMWC2026b)). The function `osm_services` of SmartRegions.jl reads from it the nodes, ways and relations with each tag over a box, the centre of each way or relation as its position, and keeps the answer for later runs. The tab Travel Time to Services of Rural Accessibility and Connectivity reads the services within the Radius and the Search Beyond around it, so that a service in the next town is found; the Next Step Services Found lists them.

## Minutes by Road to the Nearest Service

Dijkstra's algorithm finds the shortest paths from a node of a graph whose edges have lengths ([Dijkstra (1959)](#ref-Dij1959a)), and Graphs.jl implements it in Julia ([Fairbanks et al. (2021)](#ref-FBSHE...2021a)). The function `street_network` of SmartRegions.jl makes of OpenStreetMap's roads the directed graph a car may use, one-way streets one way, at the speed limit or else at a speed for the class of the road; `time_to_nearest` runs Dijkstra's algorithm from all the services at once over the graph with its edges reversed, which gives for every node the seconds to the nearest service. The tab Travel Time to Services of Rural Accessibility and Connectivity gives each cell of residents the minutes of the node of the network nearest its centre.

## Residents Within 15 and 30 Minutes

The function `share_within` of SmartRegions.jl gives the residents of a population grid whose cell lies within a distance or time, and their share. The tab Travel Time to Services of Rural Accessibility and Connectivity gives for each service the minutes within which half the residents reach it, and the share of the residents within 15 minutes, from 15 to 30 and beyond 30, from the GHSL's population grid ([Schiavina, Freire and MacManus (2023)](#ref-SFM2023a)). The Next Step Rural and Urban Residents gives the shares for the residents of rural cells and of urban clusters of the Degree of Urbanisation ([Dijkstra et al. (2021)](#ref-DFFKM...2021a)).

## References

<a id="ref-Dij1959a"></a>Dijkstra, E. W. (1959). A Note on Two Problems in Connexion with Graphs. *Numerische Mathematik*, 1(1), 269–271. [doi:10.1007/BF01386390](https://doi.org/10.1007/BF01386390)

<a id="ref-DFFKM...2021a"></a>Dijkstra, L., Florczyk, A. J., Freire, S., Kemper, T., Melchiorri, M., Pesaresi, M. and Schiavina, M. (2021). Applying the Degree of Urbanisation to the Globe: A New Harmonised Definition Reveals a Different Picture of Global Urbanisation. *Journal of Urban Economics*, 125, 103312. [doi:10.1016/j.jue.2020.103312](https://doi.org/10.1016/j.jue.2020.103312)

<a id="ref-FBSHE...2021a"></a>Fairbanks, J., Besançon, M., Schölly, S., Hoffimann, J., Eubank, N. and Karpinski, S. (2021). JuliaGraphs/Graphs.jl: an optimized graphs package for the Julia programming language. [github.com/JuliaGraphs/Graphs.jl](https://github.com/JuliaGraphs/Graphs.jl)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-Olb2026a"></a>Olbricht, R. (2026). Overpass API. [github.com/drolbr/Overpass-API](https://github.com/drolbr/Overpass-API)

<a id="ref-OSMWC2026b"></a>OpenStreetMap Wiki contributors (2026). Overpass API/Overpass QL. [wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)

<a id="ref-SFM2023a"></a>Schiavina, M., Freire, S. and MacManus, K. (2023). GHS-POP R2023A - GHS population grid multitemporal (1975-2030). [doi:10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe](https://doi.org/10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe)

<a id="ref-WNGTP...2018a"></a>Weiss, D. J., Nelson, A., Gibson, H. S., Temperley, W., Peedell, S., Lieber, A., Hancher, M., Poyart, E., Belchior, S., Fullman, N., Mappin, B., Dalrymple, U., Rozier, J., Lucas, T. C. D., Howes, R. E., Tusting, L. S., Kang, S. Y., Cameron, E., Bisanzio, D., Battle, K. E., Bhatt, S. and Gething, P. W. (2018). A Global Map of Travel Time to Cities to Assess Inequalities in Accessibility in 2015. *Nature*, 553(7688), 333–336. [doi:10.1038/nature25181](https://doi.org/10.1038/nature25181)

<a id="ref-WNVGB...2020a"></a>Weiss, D. J., Nelson, A., Vargas-Ruiz, C. A., Gligorić, K., Bavadekar, S., Gabrilovich, E., Bertozzi-Villa, A., Rozier, J., Gibson, H. S., Shekel, T., Kamath, C., Lieber, A., Schulman, K., Shao, Y., Qarkaxhija, V., Nandi, A. K., Keddie, S. H., Rumisha, S., Amratia, P., Arambepola, R., Chestnutt, E. G., Millar, J. J., Symons, T. L., Cameron, E., Battle, K. E., Bhatt, S. and Gething, P. W. (2020). Global Maps of Travel Time to Healthcare Facilities. *Nature Medicine*, 26(12), 1835–1838. [doi:10.1038/s41591-020-1059-1](https://doi.org/10.1038/s41591-020-1059-1)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Rural Access Index](rural-access-index.md) · [Public Transport Access](public-transport-access.md)
