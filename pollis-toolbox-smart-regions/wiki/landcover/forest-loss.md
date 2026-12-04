# Forest Loss

## Global Forest Change

Hansen et al. used Earth observation satellite data to map global forest loss, 2.3 million square kilometres, and gain, 0.8 million, from 2000 to 2012 at a spatial resolution of 30 m ([Hansen et al. (2013)](#ref-HPMHT...2013a)). The Global Land Analysis and Discovery laboratory of the University of Maryland, in partnership with Global Forest Watch, updates the forest loss each year from Landsat time series, to 2024 in version 1.12 ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). The function `forest_change` of SmartRegions.jl reads its layers within a square, and the tab Forest Loss of the panel Land Cover Change gives the forest of 2000 and the forest lost each year.

## Tree Cover of 2000

The layer treecover2000 gives the tree cover in the year 2000, defined as canopy closure for all vegetation taller than 5 m in height, in per cent of each cell ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). The tab Forest Loss of Land Cover Change counts as the forest of 2000 the cells whose cover is the Canopy Cover or more, and the Next Step Forest by Canopy Threshold gives the forest and its loss at covers from 10% to 75%.

## Year of Loss

The layer lossyear gives forest loss during 2000 to 2024, defined as a stand-replacement disturbance, or a change from a forest to non-forest state, encoded as 0 for no loss or the year in which the loss was detected primarily ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). The tab Forest Loss of Land Cover Change gives the hectares of the forest of 2000 lost each year from 2001 to 2024, their share of the forest of 2000 and their sum since 2001, and the Next Step Loss by Period the loss of each five years as a yearly share of the forest left at its start.

## Gain From 2000 to 2012

The layer gain gives forest gain during 2000 to 2012, defined as the inverse of loss, or a non-forest to forest change entirely within the period ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). The tab Forest Loss of Land Cover Change gives its hectares within the square, and the loss of cells below the Canopy Cover in 2000.

## Loss by Fire, Storm and Forestry

Hansen et al. found the highest rates of forest change globally in the intensive forestry of subtropical forests, and boreal forest loss due largely to fire and forestry second to that in the tropics ([Hansen et al. (2013)](#ref-HPMHT...2013a)). Version 1.12 improved the detection of boreal forest loss due to fire, of the clearing of short cycle plantations and of selective logging from 2011 ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). The tab Forest Loss of Land Cover Change does not tell the causes of loss apart; the Next Step Loss on the Map shows where and when it happened.

## A Relative Indicator of Trends

The University of Maryland describes its loss data as a relative indicator of spatiotemporal trends in forest loss, with inconsistencies due to the sensors, the number of observations and the changes of the algorithm, and advises that definitive area estimation should not be made using pixel counts, the maps being usable instead as a stratifier for a probability sample ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a); [Olofsson et al. (2014)](#ref-OFHSW...2014a)). The tab Forest Loss of Land Cover Change counts the cells of the maps.

## References

<a id="ref-Glo2025a"></a>Global Land Analysis and Discovery laboratory, University of Maryland (2025). Global Forest Change 2000-2024, Version 1.12: Data Download. [storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html](https://storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html)

<a id="ref-HPMHT...2013a"></a>Hansen, M. C., Potapov, P. V., Moore, R., Hancher, M., Turubanova, S. A., Tyukavina, A., Thau, D., Stehman, S. V., Goetz, S. J., Loveland, T. R., Kommareddy, A., Egorov, A., Chini, L., Justice, C. O. and Townshend, J. R. G. (2013). High-Resolution Global Maps of 21st-Century Forest Cover Change. *Science*, 342(6160), 850–853. [doi:10.1126/science.1244693](https://doi.org/10.1126/science.1244693)

<a id="ref-OFHSW...2014a"></a>Olofsson, P., Foody, G. M., Herold, M., Stehman, S. V., Woodcock, C. E. and Wulder, M. A. (2014). Good Practices for Estimating Area and Assessing Accuracy of Land Change. *Remote Sensing of Environment*, 148, 42–57. [doi:10.1016/j.rse.2014.02.015](https://doi.org/10.1016/j.rse.2014.02.015)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Landscape Metrics](landscape-metrics.md) · [Land Cover Accounts](land-cover-accounts.md)
