# Suitable Land

## Land-Restriction Scenarios

The potential of solar and wind power is bounded by the land that can hold it: ENSPRESO develops coherent GIS-based land-restriction scenarios across the European Union, derives the potential of solar from the irradiation and the area available for it, and for wind also considers setback distances ([Ruiz et al. (2019)](#ref-RNTSZ...2019a)). The tab Suitable Land of the panel Renewable Energy Siting excludes, cell by cell, the land a solar park should not take, in the order of its table, and the Next Step Each Exclusion Alone gives what each removes on its own.

## Land Cover

ESA WorldCover maps the land cover of 2021 at 10 m from Sentinel-1 and Sentinel-2 data in 11 classes aligned with the Land Cover Classification System of the FAO ([Zanaga et al. (2022)](#ref-ZVDDB...2022a)). The function `land_cover` of SmartRegions.jl reads it on cells of 30 m of the place's UTM zone, and the tab Suitable Land of Renewable Energy Siting keeps shrubland, grassland, bare or sparse vegetation and, as the Land Allowed chooses, cropland; tree cover, built-up land, water, wetlands, snow and ice, mangroves, and moss and lichen are always left out.

## Slope

Zevenbergen and Thorne determine the slope of each point of an altitude matrix from its neighbours ([Zevenbergen and Thorne (1987)](#ref-ZT1987a)). The function `terrain_slope` of SmartRegions.jl computes it from the four neighbours that share a side, on the Copernicus DEM GLO-30 read by `copernicus_dem` on the same cells of 30 m as WorldCover ([European Space Agency and Airbus (2022)](#ref-ESAA2022a)), and the tab Suitable Land of Renewable Energy Siting excludes the cells steeper than the Steepest Slope; the Next Step Suitable Land by Steepest Slope gives the land left at 1 to 15 degrees.

## Built-Up Land and Protected Areas

The tab Suitable Land of Renewable Energy Siting excludes the cells nearer than From Built-Up to a cell of built-up land in WorldCover, measured by the exact Euclidean distance transform of Felzenszwalb and Huttenlocher ([Felzenszwalb and Huttenlocher (2012)](#ref-FH2012a)), and those inside the areas OpenStreetMap tags as protected areas or nature reserves ([Haklay and Weber (2008)](#ref-HW2008a)), read through the Overpass API by the function `osm_protected` of SmartRegions.jl; `burned_cells` marks the cells whose centre lies inside them.

## Patches of a Minimum Size

The function `patches` of SmartRegions.jl numbers the patches of the land left by the rule of eight neighbours, cells that touch by a side or a corner being one patch, and the tab Suitable Land of Renewable Energy Siting keeps those of the Smallest Patch or more. The Next Step Suitable Land by Class gives the patches kept by size.

## Land per MW

Ong et al. measured the land use of the utility-scale solar plants of the United States, the total area being all the land enclosed by the site boundary and the direct area the land occupied by the arrays, access roads, substations, service buildings and other infrastructure ([Ong et al. (2013)](#ref-OCDMH2013a)); the capacity-weighted average of the total area over all the solar technologies they studied is 8.9 acres per MWac, about 3.6 ha. The Hectares per MW of the tab Suitable Land in Renewable Energy Siting turns the suitable land into the MW it could hold, 3.6 by default.

## References

<a id="ref-ESAA2022a"></a>European Space Agency and Airbus (2022). Copernicus DEM. [doi:10.5270/ESA-c5d3d65](https://doi.org/10.5270/ESA-c5d3d65)

<a id="ref-FH2012a"></a>Felzenszwalb, P. F. and Huttenlocher, D. P. (2012). Distance Transforms of Sampled Functions. *Theory of Computing*, 8(1), 415–428. [doi:10.4086/toc.2012.v008a019](https://doi.org/10.4086/toc.2012.v008a019)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-OCDMH2013a"></a>Ong, S., Campbell, C., Denholm, P., Margolis, R. and Heath, G. (2013). *Land-Use Requirements for Solar Power Plants in the United States*. NREL/TP-6A20-56290. Golden, CO: National Renewable Energy Laboratory. [doi:10.2172/1086349](https://doi.org/10.2172/1086349)

<a id="ref-RNTSZ...2019a"></a>Ruiz, P., Nijs, W., Tarvydas, D., Sgobbi, A., Zucker, A., Pilli, R., Jonsson, R., Camia, A., Thiel, C., Hoyer-Klick, C., Dalla Longa, F., Kober, T., Badger, J., Volker, P., Elbersen, B. S., Brosowski, A. and Thrän, D. (2019). ENSPRESO - An Open, EU-28 Wide, Transparent and Coherent Database of Wind, Solar and Biomass Energy Potentials. *Energy Strategy Reviews*, 26, 100379. [doi:10.1016/j.esr.2019.100379](https://doi.org/10.1016/j.esr.2019.100379)

<a id="ref-ZVDDB...2022a"></a>Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F. and Arino, O. (2022). ESA WorldCover 10 m 2021 v200. [doi:10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221)

<a id="ref-ZT1987a"></a>Zevenbergen, L. W. and Thorne, C. R. (1987). Quantitative analysis of land surface topography. *Earth Surface Processes and Landforms*, 12, 47–56. [doi:10.1002/esp.3290120107](https://doi.org/10.1002/esp.3290120107)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Existing Plants](existing-plants.md)
