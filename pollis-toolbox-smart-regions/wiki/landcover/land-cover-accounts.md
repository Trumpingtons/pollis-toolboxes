# Land Cover Accounts

## Impact Observatory's Annual Maps

Impact Observatory's 10m Annual Land Use Land Cover is a time series of annual global maps of 9 classes at 10 m from 2017 to 2023, derived from ESA Sentinel-2 imagery; each map is a composite of the predictions of a deep learning model through the year, trained on billions of human-labelled pixels curated by the National Geographic Society, and has an assessed average accuracy of over 75% ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)). The model was first described by Karra et al., from over 5 billion human-labelled Sentinel-2 pixels ([Karra et al. (2021)](#ref-KKSMM...2021a)). The function `land_cover` of SmartRegions.jl reads the window of a square from the maps of the Planetary Computer, and the tab Land Cover Accounts of the panel Land Cover Change gives the hectares of each class each year.

## Classes of the Maps

The classes of Impact Observatory's maps are water, trees, flooded vegetation, crops, built area, bare ground, snow and ice, clouds and rangeland ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)). The tab Land Cover Accounts of Land Cover Change counts the eight classes of the land, and leaves out the cells of clouds and without data, which the Next Step Cells Without a Class gives for each year.

## The Cross-Tabulation of Two Years

The cross-tabulation matrix of a map of an earlier date against one of a later date is a fundamental starting point in the analysis of land change ([Pontius, Shusas and McEachern (2004)](#ref-PSM2004a)): each cell of the matrix counts the cells of the land in a class of the first map and a class of the second, and its diagonal the cells that persisted. The function `cross_tabulation` of SmartRegions.jl computes it, rows the first year and columns the last, and the tab Land Cover Accounts of Land Cover Change lists its largest transitions.

## Gross Gain and Gross Loss

Pontius, Shusas and McEachern examine the cross-tabulation matrix to assess the total change of land categories according to gross gains and gross losses ([Pontius, Shusas and McEachern (2004)](#ref-PSM2004a)): the gain of a class is the total of its column less the persistence on the diagonal, and its loss the total of its row less the persistence. The function `change_components` of SmartRegions.jl gives them for each class, and the tab Land Cover Accounts of Land Cover Change in hectares.

## Net Change and Swap

The total change of each class is also the sum of two other components, net change and swap ([Pontius, Shusas and McEachern (2004)](#ref-PSM2004a)): net change is the difference between gain and loss, and swap the change of location of a class that gains in some places and loses as much in others, twice the smaller of its gain and loss. A class can have a large swap and no net change, a change that the areas of the two years alone would not show. The function `change_components` of SmartRegions.jl gives both, and the tab Land Cover Accounts of Land Cover Change prints them beside the gain and loss.

## Systematic and Random Transitions

Analysis of the components can distinguish between a clearly systematic landscape transition and a seemingly random one, and lets scientists focus on the strongest signals of systematic transitions, to link pattern to process ([Pontius, Shusas and McEachern (2004)](#ref-PSM2004a)). The Next Step Change Year by Year of the tab Land Cover Accounts in Land Cover Change gives the change between each year and the next with its largest transition, and Changes That Come and Go the cells that changed and came back to their class.

## References

<a id="ref-IME2026a"></a>Impact Observatory, Microsoft and Esri (2026). 10m Annual Land Use Land Cover (9-class) V2. [planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02)

<a id="ref-KKSMM...2021a"></a>Karra, K., Kontgis, C., Statman-Weil, Z., Mazzariello, J. C., Mathis, M. and Brumby, S. P. (2021). Global Land Use / Land Cover with Sentinel 2 and Deep Learning. *2021 IEEE International Geoscience and Remote Sensing Symposium IGARSS*, Brussels, 4704–4707. [doi:10.1109/igarss47720.2021.9553499](https://doi.org/10.1109/igarss47720.2021.9553499)

<a id="ref-PSM2004a"></a>Pontius, R. G., Shusas, E. and McEachern, M. (2004). Detecting Important Categorical Land Changes While Accounting for Persistence. *Agriculture, Ecosystems & Environment*, 101(2-3), 251–268. [doi:10.1016/j.agee.2003.09.008](https://doi.org/10.1016/j.agee.2003.09.008)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Map Agreement](map-agreement.md) · [Recent Change](recent-change.md)
