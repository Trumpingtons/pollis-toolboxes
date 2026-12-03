# Rural Accessibility and Connectivity — Overview

## Access to Roads, Services, Transport and the Internet

The panel Rural Accessibility and Connectivity looks at how well the residents of an area, in the countryside and in town, are connected: to a road open all year, to a doctor, a pharmacy, a school and a supermarket, to public transport, and to fixed and mobile internet. Its six tabs, Rural Access Index, Travel Time to Services, Public Transport, Fixed Broadband, Mobile Coverage and Measured Speeds, read open data that needs no account: the residents of the GHSL's population grid ([Schiavina, Freire and MacManus (2023)](#ref-SFM2023a)), the roads and services of OpenStreetMap ([Haklay and Weber (2008)](#ref-HW2008a)), a GTFS timetable ([MobilityData (2026)](#ref-Mob2026a)), France's statistics of fixed broadband and list of mobile sites from Arcep ([Arcep (2026a)](#ref-Arc2026a); [Arcep (2026b)](#ref-Arc2026b)), and the speeds measured by Speedtest's users ([Ookla (2026)](#ref-Ook2026a)).

## Rural Residents and Urban Clusters

The Degree of Urbanisation, endorsed by the United Nations Statistical Commission in March 2020, defines cities, towns and rural areas from a population grid of 1 km, so that countries can be compared on the same definitions ([Eurostat (2021)](#ref-Eur2021a); [Dijkstra et al. (2021)](#ref-DFFKM...2021a)). The tabs Rural Access Index, Travel Time to Services, Public Transport and Measured Speeds of Rural Accessibility and Connectivity find the urban clusters of the Degree of Urbanisation in the GHSL's grid of the epoch of Residents of, 2020 or 2025, and give the residents of the other cells, the rural residents, apart from those of the urban clusters.

## Rural Residents Within 2 km of a Road

The Rural Access Index, SDG indicator 9.1.1, is the share of a country's rural population that lives within 2 km of an all-season road ([World Bank (2024)](#ref-WB2024b)); it was established by the World Bank in 2003 ([Roberts, Shyam and Rastogi (2006)](#ref-RSR2006a)) and is now computed from spatial data ([World Bank (2016)](#ref-WB2016a); [Iimi et al. (2016)](#ref-IAADM...2016a)). The tab Rural Access Index of Rural Accessibility and Connectivity computes it from OpenStreetMap's roads, without those of earth or similar surfaces; the wiki Rural Access Index describes it.

## Minutes by Road to the Nearest Services

Weiss et al. mapped the travel time to cities ([Weiss et al. (2018)](#ref-WNGTP...2018a)) and to healthcare facilities ([Weiss et al. (2020)](#ref-WNVGB...2020a)) worldwide, and found 8.9% of the world's population beyond an hour of healthcare with motorised transport. The tab Travel Time to Services of Rural Accessibility and Connectivity gives the minutes by car from each cell of residents to the nearest doctor, pharmacy, school and supermarket of OpenStreetMap, by Dijkstra's algorithm over its roads ([Dijkstra (1959)](#ref-Dij1959a)); the wiki Travel Time to Services describes it.

## Residents Near a Served Stop

SDG indicator 11.2.1 is the share of the population with convenient access to public transport: a stop within 500 m of walking to a bus or 1 km to rail, metro or ferry, with frequent service among further criteria ([United Nations Human Settlements Programme (2025)](#ref-UNH2025b)). The tab Public Transport of Rural Accessibility and Connectivity counts the departures of each stop of a GTFS timetable on a weekday and the residents within the Walk of a served stop; the wiki Public Transport Access describes it.

## Fixed and Mobile Internet in France

Arcep publishes, for every commune of France each quarter since 2020, the premises eligible to each technology of fixed internet and to each download rate ([Arcep (2026a)](#ref-Arc2026a)), and the mobile sites of the four operators with their technologies and the programmes that built them ([Arcep (2026b)](#ref-Arc2026b)). The tabs Fixed Broadband and Mobile Coverage of Rural Accessibility and Connectivity read them for a commune and around a place; the wikis Fixed Broadband and Mobile Sites describe them.

## Speeds Measured by Users

Ookla's open data give, on tiles of about 600 m, the mean download, upload and latency of the tests of Speedtest's users each quarter since 2019, fixed and mobile ([Ookla (2026)](#ref-Ook2026a)). The tab Measured Speeds of Rural Accessibility and Connectivity gives them for rural tiles and tiles in urban clusters, anywhere in the world; the wiki Measured Speeds describes them.

## How the Tabs of Rural Accessibility and Connectivity Fit Together

The tabs of Rural Accessibility and Connectivity go from physical access to digital access. Rural Access Index asks whether the residents reach a road at all, Travel Time to Services how long the road takes them to what they need, and Public Transport whether they can make the trip without a car. Fixed Broadband and Mobile Coverage give, for France, what the networks offer, the premises eligible and the sites that transmit, and Measured Speeds what the users obtain, which can differ from what is offered.

## References

<a id="ref-Arc2026a"></a>Arcep (2026a). Ma connexion internet : données ouvertes. [data.arcep.fr/fixe/maconnexioninternet](https://data.arcep.fr/fixe/maconnexioninternet/)

<a id="ref-Arc2026b"></a>Arcep (2026b). Sites fournissant un service mobile. [data.arcep.fr/mobile/sites/documentation_sites.md](https://data.arcep.fr/mobile/sites/documentation_sites.md)

<a id="ref-Dij1959a"></a>Dijkstra, E. W. (1959). A Note on Two Problems in Connexion with Graphs. *Numerische Mathematik*, 1(1), 269–271. [doi:10.1007/BF01386390](https://doi.org/10.1007/BF01386390)

<a id="ref-DFFKM...2021a"></a>Dijkstra, L., Florczyk, A. J., Freire, S., Kemper, T., Melchiorri, M., Pesaresi, M. and Schiavina, M. (2021). Applying the Degree of Urbanisation to the Globe: A New Harmonised Definition Reveals a Different Picture of Global Urbanisation. *Journal of Urban Economics*, 125, 103312. [doi:10.1016/j.jue.2020.103312](https://doi.org/10.1016/j.jue.2020.103312)

<a id="ref-Eur2021a"></a>Eurostat (2021). *Applying the Degree of Urbanisation: A Methodological Manual to Define Cities, Towns and Rural Areas for International Comparisons, 2021 Edition*. Luxembourg: Publications Office of the European Union. [doi:10.2785/706535](https://doi.org/10.2785/706535)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-IAADM...2016a"></a>Iimi, A., Ahmed, F., Anderson, E. C., Diehl, A. S., Maiyo, L., Peralta-Quirós, T. and Rao, K. S. (2016). *New Rural Access Index: Main Determinants and Correlation to Poverty*. Policy Research Working Paper 7876. Washington, DC: World Bank. [doi:10.1596/1813-9450-7876](https://doi.org/10.1596/1813-9450-7876)

<a id="ref-Mob2026a"></a>MobilityData (2026). GTFS Schedule Reference. [gtfs.org/documentation/schedule/reference](https://gtfs.org/documentation/schedule/reference/)

<a id="ref-Ook2026a"></a>Ookla (2026). Speedtest by Ookla Global Fixed and Mobile Network Performance Map Tiles. [github.com/teamookla/ookla-open-data](https://github.com/teamookla/ookla-open-data)

<a id="ref-RSR2006a"></a>Roberts, P., Shyam, K. C. and Rastogi, C. (2006). *Rural Access Index: A Key Development Indicator*. Transport Papers TP-10. Washington, DC: World Bank. [documents.worldbank.org/curated/en/721501468330324068](http://documents.worldbank.org/curated/en/721501468330324068)

<a id="ref-SFM2023a"></a>Schiavina, M., Freire, S. and MacManus, K. (2023). GHS-POP R2023A - GHS population grid multitemporal (1975-2030). [doi:10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe](https://doi.org/10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe)

<a id="ref-UNH2025b"></a>United Nations Human Settlements Programme (2025). SDG indicator metadata: Indicator 11.2.1, Proportion of population that has convenient access to public transport, by sex, age and persons with disabilities. [unstats.un.org/sdgs/metadata/files/Metadata-11-02-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-11-02-01.pdf)

<a id="ref-WNGTP...2018a"></a>Weiss, D. J., Nelson, A., Gibson, H. S., Temperley, W., Peedell, S., Lieber, A., Hancher, M., Poyart, E., Belchior, S., Fullman, N., Mappin, B., Dalrymple, U., Rozier, J., Lucas, T. C. D., Howes, R. E., Tusting, L. S., Kang, S. Y., Cameron, E., Bisanzio, D., Battle, K. E., Bhatt, S. and Gething, P. W. (2018). A Global Map of Travel Time to Cities to Assess Inequalities in Accessibility in 2015. *Nature*, 553(7688), 333–336. [doi:10.1038/nature25181](https://doi.org/10.1038/nature25181)

<a id="ref-WNVGB...2020a"></a>Weiss, D. J., Nelson, A., Vargas-Ruiz, C. A., Gligorić, K., Bavadekar, S., Gabrilovich, E., Bertozzi-Villa, A., Rozier, J., Gibson, H. S., Shekel, T., Kamath, C., Lieber, A., Schulman, K., Shao, Y., Qarkaxhija, V., Nandi, A. K., Keddie, S. H., Rumisha, S., Amratia, P., Arambepola, R., Chestnutt, E. G., Millar, J. J., Symons, T. L., Cameron, E., Battle, K. E., Bhatt, S. and Gething, P. W. (2020). Global Maps of Travel Time to Healthcare Facilities. *Nature Medicine*, 26(12), 1835–1838. [doi:10.1038/s41591-020-1059-1](https://doi.org/10.1038/s41591-020-1059-1)

<a id="ref-WB2016a"></a>World Bank (2016). *Measuring Rural Access: Using New Technologies*. Washington, DC: World Bank. [documents.worldbank.org/curated/en/367391472117815229](http://documents.worldbank.org/curated/en/367391472117815229)

<a id="ref-WB2024b"></a>World Bank (2024). SDG indicator metadata: Indicator 9.1.1, Proportion of the rural population who live within 2 km of an all-season road. [unstats.un.org/sdgs/metadata/files/Metadata-09-01-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-09-01-01.pdf)

## See Also
- [Factsheet](factsheet.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Rural Access Index](rural-access-index.md) · [Travel Time to Services](travel-time.md) · [Public Transport Access](public-transport-access.md) · [Fixed Broadband](fixed-broadband.md) · [Mobile Sites](mobile-sites.md) · [Measured Speeds](measured-speeds.md)
