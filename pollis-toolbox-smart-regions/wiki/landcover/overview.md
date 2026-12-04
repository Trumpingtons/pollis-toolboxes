# Land Cover Change — Overview

## Maps of Land Cover and Their Change

The panel Land Cover Change looks at how the land of a place changed: how much of it is forest, crops, grass, water or built-up each year, what each class gained and lost, and where vegetation appeared or disappeared. Its six tabs, Land Cover Accounts, Forest Loss, CORINE Land Cover Flows, Forest Fragmentation, Recent Change and Map Agreement, read open data that needs no account: Impact Observatory's annual maps of 10 m ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)), ESA WorldCover ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)), Hansen's Global Forest Change ([Hansen et al. (2013)](#ref-HPMHT...2013a)), CORINE Land Cover ([European Environment Agency (2019)](#ref-EEA2019a)), and the scenes of Sentinel-2 ([Drusch et al. (2012)](#ref-DDCCF...2012a)).

## Change Detection From Satellite Data

Change detection compares data of the same place at different times; a variety of procedures have been developed, and they produce different maps of change even in the same environment ([Singh (1989)](#ref-Sin1989a)). Image differencing, principal component analysis and post-classification comparison are the most common, and no single approach is optimal and applicable to all cases ([Lu et al. (2004)](#ref-LMBM2004a)). The tabs Land Cover Accounts, Forest Fragmentation and Map Agreement of Land Cover Change compare maps already classified, and the tab Recent Change differences the NDVI of two seasons.

## Gains, Losses and Swaps of Each Class

The cross-tabulation of a map of an earlier date against one of a later date is the starting point of the analysis of land change, and its components, net change and swap as well as gross gains and gross losses, can distinguish a systematic landscape transition from a seemingly random one ([Pontius, Shusas and McEachern (2004)](#ref-PSM2004a)). The tab Land Cover Accounts of Land Cover Change gives these components for each class of Impact Observatory's maps; the wiki Land Cover Accounts describes them.

## Forest Lost Year by Year

Hansen et al. mapped global forest loss and gain from 2000 to 2012 at 30 m from Landsat ([Hansen et al. (2013)](#ref-HPMHT...2013a)), and the University of Maryland updates the loss each year, to 2024 in version 1.12 ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). The tab Forest Loss of Land Cover Change gives the forest of 2000 and its loss in each year; the wiki Forest Loss describes the layers.

## The Changes of CORINE Land Cover in Europe

CORINE Land Cover maps Europe in 44 classes of a hierarchical nomenclature of three levels, with change layers of a minimum mapping unit of 5 ha ([European Environment Agency (2019)](#ref-EEA2019a)), and its datasets from 1990 give the first opportunity to observe the European landscape by its land cover and its change ([Feranec et al. (2016)](#ref-FSHJ2016a)). The tab CORINE Land Cover Flows of Land Cover Change reads them for a place; the wiki CORINE Land Cover Flows describes them.

## The Fragmentation of a Forest

Landscape metrics quantify the structure of a landscape: area, patch density, size, edge and many more ([McGarigal and Marks (1995)](#ref-MM1995a)); the effective mesh size measures its fragmentation as the area reachable from a point chosen at random without crossing a barrier ([Jaeger (2000)](#ref-Jae2000a)). The tab Forest Fragmentation of Land Cover Change computes them for the forest of 2000 and of a later year; the wiki Landscape Metrics describes them.

## Vegetation Between Two Seasons

The NDVI, the difference of the near-infrared and red radiances divided by their sum, is sensitive to the amount of photosynthetically active vegetation ([Tucker (1979)](#ref-Tuc1979a)). The tab Recent Change of Land Cover Change takes the median NDVI of the clear days of the same months of two years of Sentinel-2, and the cells whose NDVI rose or fell; the wiki Recent Change describes it.

## Two Maps of the Same Place

Pontius and Millones recommend summarising the cross-tabulation of two maps by two parameters, quantity disagreement and allocation disagreement, rather than by Kappa indices ([Pontius and Millones (2011)](#ref-PM2011a)). The tab Map Agreement of Land Cover Change compares Impact Observatory's and ESA WorldCover's maps of the same year; the wiki Map Agreement describes it.

## How the Tabs of Land Cover Change Fit Together

The tabs of Land Cover Change go from the accounts of a place to the reliability of the maps behind them. Land Cover Accounts gives every class each year since 2017, Forest Loss the forest since 2000, and CORINE Land Cover Flows the changes of Europe since 1990. Forest Fragmentation asks how the forest left is arranged, Recent Change where the vegetation changed between two seasons, sooner than the yearly maps, and Map Agreement how far two maps of the same year agree, which bounds how much of a change between maps can be trusted.

## References

<a id="ref-DDCCF...2012a"></a>Drusch, M., Del Bello, U., Carlier, S., Colin, O., Fernandez, V., Gascon, F., Hoersch, B., Isola, C., Laberinti, P., Martimort, P., Meygret, A., Spoto, F., Sy, O., Marchese, F. and Bargellini, P. (2012). Sentinel-2: ESA's Optical High-Resolution Mission for GMES Operational Services. *Remote Sensing of Environment*, 120, 25–36. [doi:10.1016/j.rse.2011.11.026](https://doi.org/10.1016/j.rse.2011.11.026)

<a id="ref-EEA2019a"></a>European Environment Agency (2019). CORINE Land Cover 2018 (vector), Europe, 6-yearly - version 2020_20u1, May 2020. [doi:10.2909/71c95a07-e296-44fc-b22b-415f42acfdf0](https://doi.org/10.2909/71c95a07-e296-44fc-b22b-415f42acfdf0)

<a id="ref-FSHJ2016a"></a>Feranec, J., Soukup, T., Hazeu, G. and Jaffrain, G. (2016). *European Landscape Dynamics: CORINE Land Cover Data*. Boca Raton, FL: CRC Press. [doi:10.1201/9781315372860](https://doi.org/10.1201/9781315372860)

<a id="ref-Glo2025a"></a>Global Land Analysis and Discovery laboratory, University of Maryland (2025). Global Forest Change 2000-2024, Version 1.12: Data Download. [storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html](https://storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html)

<a id="ref-HPMHT...2013a"></a>Hansen, M. C., Potapov, P. V., Moore, R., Hancher, M., Turubanova, S. A., Tyukavina, A., Thau, D., Stehman, S. V., Goetz, S. J., Loveland, T. R., Kommareddy, A., Egorov, A., Chini, L., Justice, C. O. and Townshend, J. R. G. (2013). High-Resolution Global Maps of 21st-Century Forest Cover Change. *Science*, 342(6160), 850–853. [doi:10.1126/science.1244693](https://doi.org/10.1126/science.1244693)

<a id="ref-IME2026a"></a>Impact Observatory, Microsoft and Esri (2026). 10m Annual Land Use Land Cover (9-class) V2. [planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02)

<a id="ref-Jae2000a"></a>Jaeger, J. A. G. (2000). Landscape Division, Splitting Index, and Effective Mesh Size: New Measures of Landscape Fragmentation. *Landscape Ecology*, 15(2), 115–130. [doi:10.1023/a:1008129329289](https://doi.org/10.1023/a:1008129329289)

<a id="ref-LMBM2004a"></a>Lu, D., Mausel, P., Brondízio, E. and Moran, E. (2004). Change Detection Techniques. *International Journal of Remote Sensing*, 25(12), 2365–2401. [doi:10.1080/0143116031000139863](https://doi.org/10.1080/0143116031000139863)

<a id="ref-MM1995a"></a>McGarigal, K. and Marks, B. J. (1995). *FRAGSTATS: Spatial Pattern Analysis Program for Quantifying Landscape Structure*. General Technical Report PNW-GTR-351. Portland, OR: U.S. Department of Agriculture, Forest Service, Pacific Northwest Research Station. [doi:10.2737/pnw-gtr-351](https://doi.org/10.2737/pnw-gtr-351)

<a id="ref-PM2011a"></a>Pontius, R. G. and Millones, M. (2011). Death to Kappa: Birth of Quantity Disagreement and Allocation Disagreement for Accuracy Assessment. *International Journal of Remote Sensing*, 32(15), 4407–4429. [doi:10.1080/01431161.2011.552923](https://doi.org/10.1080/01431161.2011.552923)

<a id="ref-PSM2004a"></a>Pontius, R. G., Shusas, E. and McEachern, M. (2004). Detecting Important Categorical Land Changes While Accounting for Persistence. *Agriculture, Ecosystems & Environment*, 101(2-3), 251–268. [doi:10.1016/j.agee.2003.09.008](https://doi.org/10.1016/j.agee.2003.09.008)

<a id="ref-Sin1989a"></a>Singh, A. (1989). Review Article: Digital Change Detection Techniques Using Remotely-Sensed Data. *International Journal of Remote Sensing*, 10(6), 989–1003. [doi:10.1080/01431168908903939](https://doi.org/10.1080/01431168908903939)

<a id="ref-Tuc1979a"></a>Tucker, C. J. (1979). Red and photographic infrared linear combinations for monitoring vegetation. *Remote Sensing of Environment*, 8(2), 127–150. [doi:10.1016/0034-4257(79)90013-0](https://doi.org/10.1016/0034-4257(79)90013-0)

<a id="ref-ZVDDB...2022a"></a>Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F. and Arino, O. (2022). ESA WorldCover 10 m 2021 v200. [doi:10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221)

## See Also
- [Factsheet](factsheet.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Land Cover Accounts](land-cover-accounts.md) · [Forest Loss](forest-loss.md) · [CORINE Land Cover Flows](corine-flows.md) · [Landscape Metrics](landscape-metrics.md) · [Recent Change](recent-change.md) · [Map Agreement](map-agreement.md)
