# Landscape Metrics

## Quantifying Landscape Structure

FRAGSTATS is a program to quantify landscape structure, with area metrics, patch density, size and variability metrics, edge metrics, shape metrics, core area metrics, diversity metrics, and contagion and interspersion metrics, each described by McGarigal and Marks in terms of its ecological application and limitations ([McGarigal and Marks (1995)](#ref-MM1995a)). The function `landscape_metrics` of SmartRegions.jl computes a few of them for one class of a grid, and the tab Forest Fragmentation of the panel Land Cover Change for the forest of 2000 and of a later year.

## Patches by Eight Neighbours

FRAGSTATS computes metrics of the patches of a landscape, their density, size and variability among them ([McGarigal and Marks (1995)](#ref-MM1995a)). The function `patches` of SmartRegions.jl numbers the patches of a class by the rule of eight neighbours, cells that touch by a side or a corner being one patch, and the tab Forest Fragmentation of Land Cover Change gives their number and mean area, and the Next Step Patches by Size their numbers by size.

## Largest Patch Index and Edge Density

The largest patch index is the area of the largest patch as a percentage of the landscape, and the edge density the length of edge per unit area of the landscape ([McGarigal and Marks (1995)](#ref-MM1995a)). The function `landscape_metrics` of SmartRegions.jl gives the largest patch index of the class in the square, and its edge density in metres a hectare, counting the sides between a cell of the class and one of another class inside the square, not the edge of the square itself.

## Effective Mesh Size

Jaeger introduced three measures of landscape fragmentation, the degree of landscape division, the splitting index and the effective mesh size, built on the probability that two points chosen at random in a region lie in the same patch ([Jaeger (2000)](#ref-Jae2000a)). The effective mesh size, that probability times the area of the region, is the area reachable from a point chosen at random without crossing a barrier, and suits the comparison of regions of different total size. The function `landscape_metrics` of SmartRegions.jl computes it from the areas of the patches of the class and the area of the square, and the tab Forest Fragmentation of Land Cover Change gives it in hectares for both years.

## Fragmentation Over Time

The tab Forest Fragmentation of Land Cover Change takes the forest of 2000 from Global Forest Change at the Canopy Cover, and the forest of the later year as that forest without the cells lost up to its end ([Global Land Analysis and Discovery laboratory, University of Maryland (2025)](#ref-Glo2025a)). The Next Step Measures Every Five Years gives the metrics of 2000, 2005, 2010, 2015, 2020 and 2024, and Forest Then and Now draws the forest of 2000 standing or lost.

## References

<a id="ref-Glo2025a"></a>Global Land Analysis and Discovery laboratory, University of Maryland (2025). Global Forest Change 2000-2024, Version 1.12: Data Download. [storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html](https://storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html)

<a id="ref-Jae2000a"></a>Jaeger, J. A. G. (2000). Landscape Division, Splitting Index, and Effective Mesh Size: New Measures of Landscape Fragmentation. *Landscape Ecology*, 15(2), 115–130. [doi:10.1023/a:1008129329289](https://doi.org/10.1023/a:1008129329289)

<a id="ref-MM1995a"></a>McGarigal, K. and Marks, B. J. (1995). *FRAGSTATS: Spatial Pattern Analysis Program for Quantifying Landscape Structure*. General Technical Report PNW-GTR-351. Portland, OR: U.S. Department of Agriculture, Forest Service, Pacific Northwest Research Station. [doi:10.2737/pnw-gtr-351](https://doi.org/10.2737/pnw-gtr-351)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Forest Loss](forest-loss.md)
