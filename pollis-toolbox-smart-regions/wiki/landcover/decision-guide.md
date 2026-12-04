# Land Cover Change — Decision Guide

## Which Tab of Land Cover Change to Use

| Question | Tab | Data |
|---|---|---|
| How much of each class of land cover does a place have each year since 2017, and how much did each gain, lose and swap? | Land Cover Accounts | Impact Observatory's annual maps ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)) |
| How much forest did a place have in 2000, and how much was lost in each year since? | Forest Loss | Global Forest Change ([Hansen et al. (2013)](#ref-HPMHT...2013a)) |
| What did the land of a European place change from and to since 1990, and how much became artificial surfaces? | CORINE Land Cover Flows | CORINE Land Cover ([European Environment Agency (2019)](#ref-EEA2019a)) |
| Was a forest broken into more, smaller and more isolated patches? | Forest Fragmentation | Global Forest Change, with landscape metrics ([McGarigal and Marks (1995)](#ref-MM1995a)) and the effective mesh size ([Jaeger (2000)](#ref-Jae2000a)) |
| Where did vegetation appear or disappear between the same months of two years, including this year? | Recent Change | Sentinel-2 ([Drusch et al. (2012)](#ref-DDCCF...2012a)) |
| How far do two maps of the same year agree, and do they differ in quantity or in location? | Map Agreement | Impact Observatory and ESA WorldCover ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)), compared after Pontius and Millones ([Pontius and Millones (2011)](#ref-PM2011a)) |

## Choosing the Place and Radius of Land Cover Change

The Longitude and Latitude of a tab of Land Cover Change set the centre of a square, and the Radius its half side, in km. The maps are read on a grid of the UTM zone of the centre, of cells of 10 m for Impact Observatory, WorldCover and Sentinel-2 and of 30 m for Global Forest Change, so that every cell has the same area; a Radius of 10 km is 4 million cells of 10 m. A larger square reads more of each map, and takes longer the first time.

## Choosing the Years of Land Cover Accounts

Impact Observatory's maps cover 2017 to 2023 ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)). The From and To of the tab Land Cover Accounts in Land Cover Change set the years whose maps are read and the two whose cross-tabulation gives the gains, losses and swaps ([Pontius, Shusas and McEachern (2004)](#ref-PSM2004a)); the Next Step Change Year by Year gives the change between each year and the next.

## Choosing the Canopy Cover of Forest Loss and Forest Fragmentation

Global Forest Change gives the tree cover of 2000 as the canopy closure of vegetation taller than 5 m, in per cent of each cell ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)), and leaves to its users the cover from which a cell counts as forest. The Canopy Cover of the tabs Forest Loss and Forest Fragmentation in Land Cover Change sets it, 30% by default; the Next Step Forest by Canopy Threshold gives the forest and its loss at 10% to 75% together.

## Choosing the Period of CORINE Land Cover Flows

CORINE Land Cover has change layers for 1990–2000, 2000–2006, 2006–2012 and 2012–2018 ([Feranec et al. (2016)](#ref-FSHJ2016a); [European Environment Agency (2019)](#ref-EEA2019a)). The tab CORINE Land Cover Flows of Land Cover Change sums every period, and its Period chooses the one whose largest changes it lists and whose polygons the Next Step Changes on the Map draws.

## Choosing Compare With of Forest Fragmentation

The Compare With of the tab Forest Fragmentation in Land Cover Change is the later year, 2001 to 2024, whose forest is the forest of 2000 without the cells lost up to its end. The Next Step Measures Every Five Years gives the metrics of 2000, 2005, 2010, 2015, 2020 and 2024 together.

## Choosing the Seasons and Thresholds of Recent Change

Sentinel-2's Level-2A scenes cover the world from 2017 ([Main-Knorn et al. (2017)](#ref-MPLDM...2017a)). The First Year and Second Year of the tab Recent Change in Land Cover Change set the two years, and From Month and To Month the months of both, best those of the growing season of the place, so that the season is the same. The Vegetated NDVI sets the median NDVI from which a cell counts as vegetated, and the Change of NDVI the rise or fall that counts as a change; image differencing needs such a threshold to separate change from no change ([Lu et al. (2004)](#ref-LMBM2004a)).

## Choosing the Year of Map Agreement

ESA WorldCover has maps of 2020 and 2021, made with different versions of its algorithm ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)), and Impact Observatory has a map of every year from 2017 to 2023 ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)). The Year of the tab Map Agreement in Land Cover Change chooses the year of both maps.

## References

<a id="ref-DDCCF...2012a"></a>Drusch, M., Del Bello, U., Carlier, S., Colin, O., Fernandez, V., Gascon, F., Hoersch, B., Isola, C., Laberinti, P., Martimort, P., Meygret, A., Spoto, F., Sy, O., Marchese, F. and Bargellini, P. (2012). Sentinel-2: ESA's Optical High-Resolution Mission for GMES Operational Services. *Remote Sensing of Environment*, 120, 25–36. [doi:10.1016/j.rse.2011.11.026](https://doi.org/10.1016/j.rse.2011.11.026)

<a id="ref-EEA2019a"></a>European Environment Agency (2019). CORINE Land Cover 2018 (vector), Europe, 6-yearly - version 2020_20u1, May 2020. [doi:10.2909/71c95a07-e296-44fc-b22b-415f42acfdf0](https://doi.org/10.2909/71c95a07-e296-44fc-b22b-415f42acfdf0)

<a id="ref-FSHJ2016a"></a>Feranec, J., Soukup, T., Hazeu, G. and Jaffrain, G. (2016). *European Landscape Dynamics: CORINE Land Cover Data*. Boca Raton, FL: CRC Press. [doi:10.1201/9781315372860](https://doi.org/10.1201/9781315372860)

<a id="ref-Glo2025a"></a>Global Land Analysis and Discovery laboratory, University of Maryland (2025). Global Forest Change 2000-2024, Version 1.12: Data Download. [storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html](https://storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html)

<a id="ref-HPMHT...2013a"></a>Hansen, M. C., Potapov, P. V., Moore, R., Hancher, M., Turubanova, S. A., Tyukavina, A., Thau, D., Stehman, S. V., Goetz, S. J., Loveland, T. R., Kommareddy, A., Egorov, A., Chini, L., Justice, C. O. and Townshend, J. R. G. (2013). High-Resolution Global Maps of 21st-Century Forest Cover Change. *Science*, 342(6160), 850–853. [doi:10.1126/science.1244693](https://doi.org/10.1126/science.1244693)

<a id="ref-IME2026a"></a>Impact Observatory, Microsoft and Esri (2026). 10m Annual Land Use Land Cover (9-class) V2. [planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02)

<a id="ref-Jae2000a"></a>Jaeger, J. A. G. (2000). Landscape Division, Splitting Index, and Effective Mesh Size: New Measures of Landscape Fragmentation. *Landscape Ecology*, 15(2), 115–130. [doi:10.1023/a:1008129329289](https://doi.org/10.1023/a:1008129329289)

<a id="ref-LMBM2004a"></a>Lu, D., Mausel, P., Brondízio, E. and Moran, E. (2004). Change Detection Techniques. *International Journal of Remote Sensing*, 25(12), 2365–2401. [doi:10.1080/0143116031000139863](https://doi.org/10.1080/0143116031000139863)

<a id="ref-MPLDM...2017a"></a>Main-Knorn, M., Pflug, B., Louis, J., Debaecker, V., Müller-Wilm, U. and Gascon, F. (2017). Sen2Cor for Sentinel-2. *Proceedings of SPIE, Image and Signal Processing for Remote Sensing XXIII*, 1042704. [doi:10.1117/12.2278218](https://doi.org/10.1117/12.2278218)

<a id="ref-MM1995a"></a>McGarigal, K. and Marks, B. J. (1995). *FRAGSTATS: Spatial Pattern Analysis Program for Quantifying Landscape Structure*. General Technical Report PNW-GTR-351. Portland, OR: U.S. Department of Agriculture, Forest Service, Pacific Northwest Research Station. [doi:10.2737/pnw-gtr-351](https://doi.org/10.2737/pnw-gtr-351)

<a id="ref-PM2011a"></a>Pontius, R. G. and Millones, M. (2011). Death to Kappa: Birth of Quantity Disagreement and Allocation Disagreement for Accuracy Assessment. *International Journal of Remote Sensing*, 32(15), 4407–4429. [doi:10.1080/01431161.2011.552923](https://doi.org/10.1080/01431161.2011.552923)

<a id="ref-PSM2004a"></a>Pontius, R. G., Shusas, E. and McEachern, M. (2004). Detecting Important Categorical Land Changes While Accounting for Persistence. *Agriculture, Ecosystems & Environment*, 101(2-3), 251–268. [doi:10.1016/j.agee.2003.09.008](https://doi.org/10.1016/j.agee.2003.09.008)

<a id="ref-ZVDDB...2022a"></a>Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F. and Arino, O. (2022). ESA WorldCover 10 m 2021 v200. [doi:10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Land Cover Accounts](land-cover-accounts.md) · [Forest Loss](forest-loss.md) · [CORINE Land Cover Flows](corine-flows.md) · [Landscape Metrics](landscape-metrics.md) · [Recent Change](recent-change.md) · [Map Agreement](map-agreement.md)
