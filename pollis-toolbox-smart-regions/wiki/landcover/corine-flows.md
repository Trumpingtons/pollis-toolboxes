# CORINE Land Cover Flows

## CORINE Land Cover

CORINE Land Cover provides consistent and thematically detailed information on land cover and land cover changes across Europe, within the Copernicus Land Monitoring Service and coordinated by the European Environment Agency; its datasets are based on the classification of satellite images by the national teams of the participating countries, integrated into a seamless map of Europe ([European Environment Agency (2019)](#ref-EEA2019a)). The function `corine` of SmartRegions.jl reads the polygons of a year within a box from the European Environment Agency's map services, and the tab CORINE Land Cover Flows of the panel Land Cover Change gives the hectares of each class of the first level in 1990 and 2018.

## Classes and Minimum Mapping Units

CORINE Land Cover has 44 classes in a hierarchical nomenclature of three levels; the minimum mapping unit of its status layers is 25 ha, and the minimum width of linear elements 100 m ([European Environment Agency (2019)](#ref-EEA2019a)). Its first level has five classes: artificial surfaces, agricultural areas, forest and semi-natural areas, wetlands, and water bodies. The tab CORINE Land Cover Flows of Land Cover Change names each class of the third level and sums the first.

## Layers of Change

The change layers of CORINE Land Cover have a higher resolution than its status layers, a minimum mapping unit of 5 ha for land cover changes ([European Environment Agency (2019)](#ref-EEA2019a)), and the datasets of changes of 1990–2000, 2000–2006 and 2006–2012 gave the first opportunity to observe the changes of the European landscape ([Feranec et al. (2016)](#ref-FSHJ2016a)). The function `corine_changes` of SmartRegions.jl reads the polygons of the changes of a period with the class each was and became, and the tab CORINE Land Cover Flows of Land Cover Change reads every period from 1990–2000 to 2012–2018.

## Changes by What the Land Was and Became

Each polygon of a change layer carries the class of the land at the start of the period and at its end ([European Environment Agency (2019)](#ref-EEA2019a)). The tab CORINE Land Cover Flows of Land Cover Change sums the hectares of each period changed in all, taken by artificial surfaces from another class, changed within artificial surfaces and within agriculture, turned from forests and semi-natural areas into agriculture and back, and changed within forests; it lists the ten largest changes of the Period by class, and the Next Step Changes by What the Land Became gives each period by the first-level class reached.

## Land Taken by Artificial Surfaces

CORINE Land Cover supports the monitoring of urban land take among the priorities of the Environment Action Programmes of the European Union ([European Environment Agency (2019)](#ref-EEA2019a)), and its changes serve to monitor urban dynamics ([Feranec et al. (2016)](#ref-FSHJ2016a)). The tab CORINE Land Cover Flows of Land Cover Change counts as land taken the hectares that became artificial surfaces from any other class, and the Next Step Land Take by What Was Taken gives the classes they were and became from 1990 to 2018.

## References

<a id="ref-EEA2019a"></a>European Environment Agency (2019). CORINE Land Cover 2018 (vector), Europe, 6-yearly - version 2020_20u1, May 2020. [doi:10.2909/71c95a07-e296-44fc-b22b-415f42acfdf0](https://doi.org/10.2909/71c95a07-e296-44fc-b22b-415f42acfdf0)

<a id="ref-FSHJ2016a"></a>Feranec, J., Soukup, T., Hazeu, G. and Jaffrain, G. (2016). *European Landscape Dynamics: CORINE Land Cover Data*. Boca Raton, FL: CRC Press. [doi:10.1201/9781315372860](https://doi.org/10.1201/9781315372860)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Land Cover Accounts](land-cover-accounts.md)
