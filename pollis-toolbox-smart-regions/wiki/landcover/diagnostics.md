# Land Cover Change — Diagnostics

## Maps That Are Not Perfect

Each of Impact Observatory's maps has an assessed average accuracy of over 75% ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)), so a share of its cells is misclassified each year, and a change between two years can be an error in either. The tabs Land Cover Accounts and Map Agreement of Land Cover Change count cells as the maps class them. The Next Step Changes That Come and Go of Land Cover Accounts gives the cells whose class changed and came back, which an error of one year produces.

## Areas From Counts of Pixels

Olofsson et al. recommend estimating the area of a change from a probability sample of reference observations, with confidence intervals, rather than from the counts of pixels of a map ([Olofsson et al. (2014)](#ref-OFHSW...2014a)), and the University of Maryland advises that definitive area estimation should not be made using pixel counts from the forest loss layers ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). The tabs of Land Cover Change give the hectares of the cells of each map, which describe the maps rather than estimate the areas on the ground.

## Loss That Includes Harvests

Global Forest Change defines forest loss as a stand-replacement disturbance, a change from a forest to a non-forest state ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)), whatever its cause, and Hansen et al. found the highest rates of forest change in the intensive forestry of subtropical forests ([Hansen et al. (2013)](#ref-HPMHT...2013a)). The tab Forest Loss of Land Cover Change counts as lost a plantation felled and replanted, a forest burnt and one cleared for crops alike.

## Years of Loss Not Mapped Alike

Version 1.12 of Global Forest Change reprocessed the loss from 2011 with Landsat 8 and later sensors and improved models, but not the years before 2011, so the loss of different years is mapped differently, and a 3-year moving average is often useful in discerning trends ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). The tabs Forest Loss and Forest Fragmentation of Land Cover Change give the loss of each year as mapped; the Next Step Loss by Period sums it over five years.

## Gain Only to 2012

Global Forest Change gives the forest gained from 2000 to 2012 only, as a non-forest to forest change within that period ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). The tab Forest Loss of Land Cover Change gives that gain beside the loss to 2024, and the tab Forest Fragmentation takes the forest of a later year as the forest of 2000 less the cells lost, without the forest that grew since.

## Changes of 5 ha or More in CORINE

CORINE Land Cover's status layers have a minimum mapping unit of 25 ha and its change layers one of 5 ha ([European Environment Agency (2019)](#ref-EEA2019a)), so a change smaller than 5 ha does not appear. The tab CORINE Land Cover Flows of Land Cover Change keeps the parts of the polygons inside the square, which can be smaller; the Next Step Changes by Size gives the changed polygons by size.

## The European Environment Agency's Services

The tab CORINE Land Cover Flows of Land Cover Change reads the layers of CORINE Land Cover from the European Environment Agency's map services, and keeps each answer in the folder corine. When the services are unavailable the tab stops with the error of the service; the answers already kept are read again without the internet.

## Two Maps From Different Algorithms

The WorldCover maps of 2020 and 2021 were made with different versions of the algorithm, so changes between them include both real changes and changes due to the algorithms ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)); version 2 of Impact Observatory's maps reduced the anomalous change between bare ground and the vegetated classes of its earlier release ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)). The tab Map Agreement of Land Cover Change compares two products of the same year, and their disagreement includes the differences of their definitions of each class.

## Classes That Do Not Match

Impact Observatory's maps have nine classes ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)) and WorldCover's eleven, aligned with the Land Cover Classification System of the FAO ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)). The tab Map Agreement of Land Cover Change puts both on eight common classes: WorldCover's shrubland, grassland and moss and lichen together as grass and shrubs, its mangroves with trees, and Impact Observatory's rangeland as grass and shrubs. A cell of shrubs among trees, or of grass among crops, may be classed differently by the two only by their definitions.

## The Edge of the Square

Landscape metrics depend on the extent of the landscape analysed ([McGarigal and Marks (1995)](#ref-MM1995a)). The tab Forest Fragmentation of Land Cover Change computes them within the square of the Radius: a patch cut by the edge of the square counts only its part inside, and is smaller than on the ground. The Next Step Patches at the Edge of the Square gives the patches that touch it and the share of the forest they hold.

## Clouds and Clear Days of Sentinel-2

The Scene Classification map of Sen2Cor gives, for each scene of Sentinel-2 Level-2A, the cells of cloud, shadow, snow and water ([Main-Knorn et al. (2017)](#ref-MPLDM...2017a)). The tab Recent Change of Land Cover Change takes each cell only on the days it classes vegetation or bare soil, once a day where the scenes of two tiles overlap, so a cell seen on few days has a less certain median; the Next Step Scenes and Clear Views gives the scenes and the days each cell was seen clearly.

## Season and Phenology

The NDVI follows the amount of photosynthetically active vegetation ([Tucker (1979)](#ref-Tuc1979a)), which rises and falls with the season, with the crops sown and harvested, and with the rain of the year. The tab Recent Change of Land Cover Change compares the same months of two years, so that the season is the same; a field left fallow in one year, or a wet year after a dry one, changes the NDVI without a change of land cover.

## References

<a id="ref-EEA2019a"></a>European Environment Agency (2019). CORINE Land Cover 2018 (vector), Europe, 6-yearly - version 2020_20u1, May 2020. [doi:10.2909/71c95a07-e296-44fc-b22b-415f42acfdf0](https://doi.org/10.2909/71c95a07-e296-44fc-b22b-415f42acfdf0)

<a id="ref-Glo2025a"></a>Global Land Analysis and Discovery laboratory, University of Maryland (2025). Global Forest Change 2000-2024, Version 1.12: Data Download. [storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html](https://storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html)

<a id="ref-HPMHT...2013a"></a>Hansen, M. C., Potapov, P. V., Moore, R., Hancher, M., Turubanova, S. A., Tyukavina, A., Thau, D., Stehman, S. V., Goetz, S. J., Loveland, T. R., Kommareddy, A., Egorov, A., Chini, L., Justice, C. O. and Townshend, J. R. G. (2013). High-Resolution Global Maps of 21st-Century Forest Cover Change. *Science*, 342(6160), 850–853. [doi:10.1126/science.1244693](https://doi.org/10.1126/science.1244693)

<a id="ref-IME2026a"></a>Impact Observatory, Microsoft and Esri (2026). 10m Annual Land Use Land Cover (9-class) V2. [planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02)

<a id="ref-MPLDM...2017a"></a>Main-Knorn, M., Pflug, B., Louis, J., Debaecker, V., Müller-Wilm, U. and Gascon, F. (2017). Sen2Cor for Sentinel-2. *Proceedings of SPIE, Image and Signal Processing for Remote Sensing XXIII*, 1042704. [doi:10.1117/12.2278218](https://doi.org/10.1117/12.2278218)

<a id="ref-MM1995a"></a>McGarigal, K. and Marks, B. J. (1995). *FRAGSTATS: Spatial Pattern Analysis Program for Quantifying Landscape Structure*. General Technical Report PNW-GTR-351. Portland, OR: U.S. Department of Agriculture, Forest Service, Pacific Northwest Research Station. [doi:10.2737/pnw-gtr-351](https://doi.org/10.2737/pnw-gtr-351)

<a id="ref-OFHSW...2014a"></a>Olofsson, P., Foody, G. M., Herold, M., Stehman, S. V., Woodcock, C. E. and Wulder, M. A. (2014). Good Practices for Estimating Area and Assessing Accuracy of Land Change. *Remote Sensing of Environment*, 148, 42–57. [doi:10.1016/j.rse.2014.02.015](https://doi.org/10.1016/j.rse.2014.02.015)

<a id="ref-Tuc1979a"></a>Tucker, C. J. (1979). Red and photographic infrared linear combinations for monitoring vegetation. *Remote Sensing of Environment*, 8(2), 127–150. [doi:10.1016/0034-4257(79)90013-0](https://doi.org/10.1016/0034-4257(79)90013-0)

<a id="ref-ZVDDB...2022a"></a>Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F. and Arino, O. (2022). ESA WorldCover 10 m 2021 v200. [doi:10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Decision Guide](decision-guide.md) · [Land Cover Accounts](land-cover-accounts.md) · [Forest Loss](forest-loss.md) · [CORINE Land Cover Flows](corine-flows.md) · [Landscape Metrics](landscape-metrics.md) · [Recent Change](recent-change.md) · [Map Agreement](map-agreement.md)
