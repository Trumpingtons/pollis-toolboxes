# Map Agreement

## Two Maps of the Same Year

ESA WorldCover provides a global map of land cover at 10 m for 2020 and 2021 from Sentinel-1 and Sentinel-2 data, with 11 classes aligned with the Land Cover Classification System of the FAO ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)), and Impact Observatory a map of 9 classes at 10 m for each year from 2017 to 2023 from Sentinel-2 ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)). The function `land_cover` of SmartRegions.jl reads both on the same grid of the UTM zone of a place, and the tab Map Agreement of the panel Land Cover Change compares them for the same year.

## Common Classes

The function `recoded` of SmartRegions.jl puts the classes of each map on eight common classes, by the crosswalks `IO_COMMON` and `WORLDCOVER_COMMON`: water, trees, wetland vegetation, crops, built-up, bare ground, snow and ice, and grass and shrubs. The tab Map Agreement of Land Cover Change cross-tabulates the two maps on them, rows Impact Observatory and columns WorldCover, leaving out the cells either map leaves without a class.

## Beyond Kappa

Pontius and Millones examined five Kappa indices, which compare a map's observed accuracy with that expected of baseline maps of random quantity and random allocation, and concluded that they are useless, misleading or flawed for the practical applications of remote sensing; they recommend summarising the cross-tabulation matrix with two simpler parameters, quantity disagreement and allocation disagreement ([Pontius and Millones (2011)](#ref-PM2011a)). The function `map_agreement` of SmartRegions.jl computes them, with the agreement, from the cross-tabulation.

## Quantity Disagreement

Quantity disagreement is the part of the difference between two maps due to a less than perfect match in the proportions of the classes ([Pontius and Millones (2011)](#ref-PM2011a)): for each class, the difference between its share of the cells in one map and in the other, the sum over the classes halved. The tab Map Agreement of Land Cover Change gives it in per cent of the cells, and the Next Step Disagreement by Class each class's part of it and which map has more of the class.

## Allocation Disagreement

Allocation disagreement is the part of the difference between two maps due to a less than perfect match in the spatial allocation of the classes, given their proportions ([Pontius and Millones (2011)](#ref-PM2011a)): for each class, twice the smaller of its cells in one map that the other puts in another class and the reverse, the sum over the classes halved. Agreement, quantity disagreement and allocation disagreement sum to one. The tab Map Agreement of Land Cover Change gives all three, and the Next Step Where the Maps Disagree draws the cells the two maps class differently.

## Accuracy Against a Reference

Comparing two maps says how far they agree, not which is right: the accuracy of a map is assessed against a reference classification more accurate than the map, on a probability sample, with an error matrix in proportions of area ([Olofsson et al. (2014)](#ref-OFHSW...2014a)). The tab Map Agreement of Land Cover Change compares two maps of the same year, and the same measures apply when one of them is a reference ([Pontius and Millones (2011)](#ref-PM2011a)).

## References

<a id="ref-IME2026a"></a>Impact Observatory, Microsoft and Esri (2026). 10m Annual Land Use Land Cover (9-class) V2. [planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02)

<a id="ref-OFHSW...2014a"></a>Olofsson, P., Foody, G. M., Herold, M., Stehman, S. V., Woodcock, C. E. and Wulder, M. A. (2014). Good Practices for Estimating Area and Assessing Accuracy of Land Change. *Remote Sensing of Environment*, 148, 42–57. [doi:10.1016/j.rse.2014.02.015](https://doi.org/10.1016/j.rse.2014.02.015)

<a id="ref-PM2011a"></a>Pontius, R. G. and Millones, M. (2011). Death to Kappa: Birth of Quantity Disagreement and Allocation Disagreement for Accuracy Assessment. *International Journal of Remote Sensing*, 32(15), 4407–4429. [doi:10.1080/01431161.2011.552923](https://doi.org/10.1080/01431161.2011.552923)

<a id="ref-ZVDDB...2022a"></a>Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F. and Arino, O. (2022). ESA WorldCover 10 m 2021 v200. [doi:10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Land Cover Accounts](land-cover-accounts.md)
