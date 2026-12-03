# Rural Accessibility and Connectivity — Decision Guide

## Which Tab of Rural Accessibility and Connectivity to Use

| Question | Tab | Data |
|---|---|---|
| How many rural residents live within 2 km of a road open all year, and how many beyond it? | Rural Access Index | OpenStreetMap ([Haklay and Weber (2008)](#ref-HW2008a)) and GHS-POP ([Schiavina, Freire and MacManus (2023)](#ref-SFM2023a)) |
| How many minutes by road separate the residents from a doctor, a pharmacy, a school and a supermarket? | Travel Time to Services | OpenStreetMap through the Overpass API ([Olbricht (2026)](#ref-Olb2026a)), and GHS-POP |
| How many residents live near a stop, and how much service do the stops have on a weekday? | Public Transport | A GTFS timetable ([MobilityData (2026)](#ref-Mob2026a)), and GHS-POP |
| Which download rates and technologies can the premises of a French commune have, and how fast did fibre come? | Fixed Broadband | Arcep's Ma connexion internet ([Arcep (2026a)](#ref-Arc2026a)) |
| Which operators and technologies serve a place in France, and which sites did the rural programmes build? | Mobile Coverage | Arcep's mobile sites ([Arcep (2026b)](#ref-Arc2026b)) |
| How fast are fixed and mobile connections in practice, in the countryside and in town, and how did they change? | Measured Speeds | Speedtest by Ookla's open data ([Ookla (2026)](#ref-Ook2026a)) |

## Choosing the Place and Radius of Rural Accessibility and Connectivity

The Longitude and Latitude of a tab of Rural Accessibility and Connectivity set the centre of its area, and the Radius the half side of the square, in km, whose residents are counted, or, in Mobile Coverage, the distance within which the sites are counted. The urban clusters of the Degree of Urbanisation are found within the square only ([Dijkstra et al. (2021)](#ref-DFFKM...2021a)), so a square that holds the whole of the towns of the area separates rural and urban residents best. A larger square reads more of OpenStreetMap and of the GHSL, and takes longer the first time.

## Choosing the Distance of Rural Access Index

The Rural Access Index counts the rural residents within 2 km of an all-season road, a norm applied in the same way in every country ([World Bank (2024)](#ref-WB2024b)), and the Distance of the tab Rural Access Index in Rural Accessibility and Connectivity is 2 km by default. Another Distance answers another question, as the residents within a walk of a road for a service of its own; the Next Step Access at Other Distances gives the share within 1, 2, 3, 5 and 10 km together.

## Choosing the Search Beyond of Travel Time to Services

The nearest service of a resident near the edge of the square may lie outside it. The Search Beyond of the tab Travel Time to Services in Rural Accessibility and Connectivity sets how far beyond the square the roads and services of OpenStreetMap are read, in km; a remote area whose nearest hospital is in a town far away needs a larger one, and the minutes of a resident whose nearest service lies beyond it are those of a farther one inside it.

## Choosing the Timetable, Walk and Departures of Public Transport

SDG indicator 11.2.1 takes 500 m of walking to a low-capacity stop, such as a bus stop, and 1 km to a high-capacity one, such as rail, metro or ferry, and lists frequent service among its further criteria ([United Nations Human Settlements Programme (2025)](#ref-UNH2025b)). The tab Public Transport of Rural Accessibility and Connectivity takes the GTFS Timetable of the agency that serves the area, as an address or a file, the Walk in metres to a stop, and the Departures a Day a stop needs to count as served; the Next Step Access With More Service gives the share for 1 to 100 departures.

## Choosing Residents of 2020 or 2025

GHS-POP R2023A gives estimates of the residents every five years from 1975 to 2020, and projections to 2025 and 2030 ([Schiavina, Freire and MacManus (2023)](#ref-SFM2023a)). The Residents of input of Rural Accessibility and Connectivity chooses the epoch for the tabs Rural Access Index, Travel Time to Services, Public Transport and Measured Speeds: 2020, the last estimate, or 2025, the projection nearest today.

## Choosing the Commune and Rates By of Fixed Broadband

The Commune of the tab Fixed Broadband in Rural Accessibility and Connectivity is the INSEE code of a commune of France, whose premises are set against its department and France. Arcep gives the rates of all technologies, of terrestrial technologies and of wired ones ([Arcep (2026a)](#ref-Arc2026a)); Rates By chooses which: Wired Lines shows what fibre, cable and DSL offer, Terrestrial adds the radios and fixed 4G, and All, With Satellite counts satellite, which brings most rates close to every premises.

## Choosing the From of Measured Speeds

Ookla's tiles begin in the first quarter of 2019 ([Ookla (2026)](#ref-Ook2026a)). The From of the tab Measured Speeds in Rural Accessibility and Connectivity sets the first year read: a later year reads fewer of Ookla's files, faster the first time, and the tiles of each quarter read are kept in the Folder for later runs.

## References

<a id="ref-Arc2026a"></a>Arcep (2026a). Ma connexion internet : données ouvertes. [data.arcep.fr/fixe/maconnexioninternet](https://data.arcep.fr/fixe/maconnexioninternet/)

<a id="ref-Arc2026b"></a>Arcep (2026b). Sites fournissant un service mobile. [data.arcep.fr/mobile/sites/documentation_sites.md](https://data.arcep.fr/mobile/sites/documentation_sites.md)

<a id="ref-DFFKM...2021a"></a>Dijkstra, L., Florczyk, A. J., Freire, S., Kemper, T., Melchiorri, M., Pesaresi, M. and Schiavina, M. (2021). Applying the Degree of Urbanisation to the Globe: A New Harmonised Definition Reveals a Different Picture of Global Urbanisation. *Journal of Urban Economics*, 125, 103312. [doi:10.1016/j.jue.2020.103312](https://doi.org/10.1016/j.jue.2020.103312)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-Mob2026a"></a>MobilityData (2026). GTFS Schedule Reference. [gtfs.org/documentation/schedule/reference](https://gtfs.org/documentation/schedule/reference/)

<a id="ref-Olb2026a"></a>Olbricht, R. (2026). Overpass API. [github.com/drolbr/Overpass-API](https://github.com/drolbr/Overpass-API)

<a id="ref-Ook2026a"></a>Ookla (2026). Speedtest by Ookla Global Fixed and Mobile Network Performance Map Tiles. [github.com/teamookla/ookla-open-data](https://github.com/teamookla/ookla-open-data)

<a id="ref-SFM2023a"></a>Schiavina, M., Freire, S. and MacManus, K. (2023). GHS-POP R2023A - GHS population grid multitemporal (1975-2030). [doi:10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe](https://doi.org/10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe)

<a id="ref-UNH2025b"></a>United Nations Human Settlements Programme (2025). SDG indicator metadata: Indicator 11.2.1, Proportion of population that has convenient access to public transport, by sex, age and persons with disabilities. [unstats.un.org/sdgs/metadata/files/Metadata-11-02-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-11-02-01.pdf)

<a id="ref-WB2024b"></a>World Bank (2024). SDG indicator metadata: Indicator 9.1.1, Proportion of the rural population who live within 2 km of an all-season road. [unstats.un.org/sdgs/metadata/files/Metadata-09-01-01.pdf](https://unstats.un.org/sdgs/metadata/files/Metadata-09-01-01.pdf)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Rural Access Index](rural-access-index.md) · [Travel Time to Services](travel-time.md) · [Public Transport Access](public-transport-access.md) · [Fixed Broadband](fixed-broadband.md) · [Mobile Sites](mobile-sites.md) · [Measured Speeds](measured-speeds.md)
