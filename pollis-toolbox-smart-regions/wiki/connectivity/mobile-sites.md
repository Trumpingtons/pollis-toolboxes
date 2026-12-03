# Mobile Sites

## Sites That Provide a Mobile Service

The sites of a mobile network are the equipment, generally on high points, needed for the radio transmission of the network: a site usually has several antennas and may carry several technologies, 2G, 3G, 4G and 5G, and a site shared between several operators is called pooled ([Arcep (2026b)](#ref-Arc2026b)). Arcep collects the list of sites each quarter from the operators and publishes the sites open commercially in France whose equivalent isotropic radiated power is above 5 W. The function `arcep_sites` of SmartRegions.jl reads the sites of metropolitan France of the last quarter, and the tab Mobile Coverage of the panel Rural Accessibility and Connectivity counts those within the Radius of the place by operator.

## Technologies and Capacity of a Site

Arcep's list of sites says for each site its operator, its position, the identifier it shares with other operators when pooled, whether it carries 2G, 3G, 4G and 5G, the bands of its 5G, the date 5G opened there, and whether its maximum theoretical capacity is 240 Mbit/s or more ([Arcep (2026b)](#ref-Arc2026b)). The tab Mobile Coverage of Rural Accessibility and Connectivity gives for each operator its sites within the Radius, those with each technology, those of 240 Mbit/s or more, those shared, and the km from the place to its nearest site with 4G and with 5G; the Next Step Shared Sites counts the shared sites and the technologies they carry.

## Sites From the Programmes for Rural Coverage

Arcep's list marks the sites built under the programme of white zones in town centres (zones blanches – centres-bourgs), under the targeted coverage scheme (Dispositif de Couverture Ciblée) and under the programme France Mobile ([Arcep (2026b)](#ref-Arc2026b)). The function `arcep_sites` of SmartRegions.jl keeps the first two as `white_zone` and `targeted`. The tab Mobile Coverage of Rural Accessibility and Connectivity counts them for each operator, and the Next Step Programmes for Rural Coverage gives their share of the sites around the place, in its department and in France.

## The Rollout of 5G

Arcep also publishes a count of the 5G sites of each operator over time, for France, its zones, regions and departments ([Arcep (2026b)](#ref-Arc2026b)). The function `arcep_sites` of SmartRegions.jl writes it to the table `history`. The tab Mobile Coverage of Rural Accessibility and Connectivity gives the year 5G opened on the sites around the place, and the Next Step 5G in the Department draws the 5G sites of each operator in the place's department since 2020.

## Sites, Not Coverage

A site's position and technologies say where an operator transmits, not where its signal is received: Arcep's list of sites holds no coverage area or signal level ([Arcep (2026b)](#ref-Arc2026b)). The tab Mobile Coverage of Rural Accessibility and Connectivity measures the km from the place to each site by an equirectangular approximation, which over a few tens of km differs little from the distance on the sphere, and reads the sites of metropolitan France only.

## References

<a id="ref-Arc2026b"></a>Arcep (2026b). Sites fournissant un service mobile. [data.arcep.fr/mobile/sites/documentation_sites.md](https://data.arcep.fr/mobile/sites/documentation_sites.md)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Fixed Broadband](fixed-broadband.md) · [Measured Speeds](measured-speeds.md)
