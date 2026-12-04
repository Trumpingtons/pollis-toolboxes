# Existing Plants

## Plants and Generators in OpenStreetMap

OpenStreetMap's contributors edit the world map collaboratively ([Haklay and Weber (2008)](#ref-HW2008a)). The function `osm_power` of SmartRegions.jl reads the features it tags as power plants and as generators from the Overpass API ([Olbricht (2026)](#ref-Olb2026a)), and the tab Existing Plants of the panel Renewable Energy Siting gives the plants and the generators of each source in the square.

## Sources and Output

The function `osm_power` of SmartRegions.jl takes the source of a plant and of a generator from their tags, and their output in MW from the output tagged with its unit, in W, kW, MW or GW, leaving it empty when it is not a number with a unit. The tab Existing Plants of Renewable Energy Siting gives, for each source, the plants and how many of them have an output, the MW tagged, and the same for the generators; the Next Step What the Tags Leave Out gives what is missing, and Capacity by Source the MW of the plants against that of the generators.

## The Area of a Plant

A plant mapped by its outline has an area: the function `osm_power` of SmartRegions.jl gives the hectares, on the ellipsoid, of a plant mapped as an area, as a closed outline or as a relation with areas among its parts, and none for a plant mapped only by points, such as the turbines of a wind farm. The tab Existing Plants of Renewable Energy Siting gives the hectares of each source.

## Hectares per MW

Ong et al. distinguish the total area of a solar plant, all the land enclosed by the site boundary, from its direct area, the land occupied by the arrays, access roads, substations, service buildings and other infrastructure ([Ong et al. (2013)](#ref-OCDMH2013a)). The tab Existing Plants of Renewable Energy Siting divides the hectares of the plants of each source that have both an area and an output by their MW, an area enclosed by the outline OpenStreetMap maps, which can be compared with the Hectares per MW of the tab Suitable Land.

## Start Dates

The Next Step Plants by Start Year of Existing Plants in Renewable Energy Siting counts the plants and the generators by the first four digits of their tag start_date, and their MW; those without the tag are counted apart. The Next Step Largest Plants gives the ten plants of the largest output, with their hectares per MW.

## References

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-Olb2026a"></a>Olbricht, R. (2026). Overpass API. [github.com/drolbr/Overpass-API](https://github.com/drolbr/Overpass-API)

<a id="ref-OCDMH2013a"></a>Ong, S., Campbell, C., Denholm, P., Margolis, R. and Heath, G. (2013). *Land-Use Requirements for Solar Power Plants in the United States*. NREL/TP-6A20-56290. Golden, CO: National Renewable Energy Laboratory. [doi:10.2172/1086349](https://doi.org/10.2172/1086349)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Distance to the Grid](grid-distance.md) · [Suitable Land](suitable-land.md)
