# Wildfire

## MODIS's Burned Area

The Terra and Aqua combined MCD64A1 version 6.1 burned area product is a monthly, global gridded product of 500 m containing per-pixel burned-area and quality information; its algorithm uses MODIS surface reflectance with active fire observations, and encodes the date of burn as the ordinal day of the calendar year, with special values for unburned land, missing data and water ([Giglio et al. (2021)](#ref-GJBR2021a)). The tab Wildfire of the panel Natural Hazards reads it month by month through Microsoft's Planetary Computer ([Microsoft (2026)](#ref-Mic2026a)), with the function `burned_area` of SmartRegions.jl.

## The Collection 6 Algorithm

Giglio et al. describe the refinements of the 500 m burned area algorithm in Collection 6: better detection of small burns, a modest reduction of the uncertainty of the burn date, and a large reduction of the unmapped areas; of the burned cells of Collection 6, 44% were detected on the same day as an active fire and 68% within 2 days ([Giglio et al. (2018)](#ref-GBRHJ2018a)). The tab Wildfire of Natural Hazards takes the day each cell burned as MCD64A1 gives it, and counts the months by that day.

## Cells of 500 m in the Place's UTM Zone

The function `burned_area` of SmartRegions.jl reads only the window of each month's Burn_Date around the place and puts it on a grid of 500 m of the place's UTM zone, by the nearest cell, so that each cell burned counts 25 ha. The tab Wildfire of Natural Hazards sums the cells of each year and of each month of the calendar within a square of the Radius around the place, and counts how many times each cell burned; the Next Step How Often the Same Land Burned gives the hectares burned once, twice and more, and the years between two fires of the same cell.

## The Normalized Burn Ratio

Key and Benson define the Normalized Burn Ratio from Landsat's near infrared and shortwave infrared bands, and its temporal difference between before and after a fire, the dNBR, as a measure of burn severity, the magnitude of ecological change caused by fire; the Composite Burn Index, rated on plots in the field, can calibrate and validate it ([Key and Benson (2006)](#ref-KB2006a)). The Next Step Burn Severity of the Largest Year of the tab Wildfire of Natural Hazards computes the dNBR with the function `burn_severity` of SmartRegions.jl, from the median NBR of the clear scenes of the 40 days before the first burn of the year and of the 40 days after the last.

## Sentinel-2 in Place of Landsat

Sentinel-2 provides systematic global acquisitions of high-resolution multispectral imagery with a high revisit frequency ([Drusch et al. (2012)](#ref-DDCCF...2012a)); Element 84's Earth Search serves its Level-2A scenes ([Element 84 (2026)](#ref-E2026a)). The function `burn_severity` of SmartRegions.jl takes the NBR from Sentinel-2's bands B8A, near infrared, and B12, shortwave infrared, counting a cell only where the scene classification sees it clearly, and the Next Step Burn Severity of the Largest Year of the tab Wildfire of Natural Hazards reads them on cells of 40 m within 10 km of the place.

## Levels of Severity

Key and Benson give ranges of the dNBR for enhanced regrowth, unburned land and low, moderate-low, moderate-high and high severity, and note that the ranges are flexible and depend on the pair of scenes ([Key and Benson (2006)](#ref-KB2006a)). The Next Step Burn Severity of the Largest Year of the tab Wildfire of Natural Hazards gives the hectares and the share of the cells in each of their ranges, and maps the cells of low severity or more.

## References

<a id="ref-DDCCF...2012a"></a>Drusch, M., Del Bello, U., Carlier, S., Colin, O., Fernandez, V., Gascon, F., Hoersch, B., Isola, C., Laberinti, P., Martimort, P., Meygret, A., Spoto, F., Sy, O., Marchese, F. and Bargellini, P. (2012). Sentinel-2: ESA's Optical High-Resolution Mission for GMES Operational Services. *Remote Sensing of Environment*, 120, 25–36. [doi:10.1016/j.rse.2011.11.026](https://doi.org/10.1016/j.rse.2011.11.026)

<a id="ref-E2026a"></a>Element 84 (2026). Earth Search: Sentinel-2 Level-2A. [element84.com/earth-search](https://element84.com/earth-search/)

<a id="ref-GBRHJ2018a"></a>Giglio, L., Boschetti, L., Roy, D. P., Humber, M. L. and Justice, C. O. (2018). The Collection 6 MODIS Burned Area Mapping Algorithm and Product. *Remote Sensing of Environment*, 217, 72–85. [doi:10.1016/j.rse.2018.08.005](https://doi.org/10.1016/j.rse.2018.08.005)

<a id="ref-GJBR2021a"></a>Giglio, L., Justice, C., Boschetti, L. and Roy, D. (2021). MODIS/Terra+Aqua Burned Area Monthly L3 Global 500m SIN Grid V061. [doi:10.5067/modis/mcd64a1.061](https://doi.org/10.5067/modis/mcd64a1.061)

<a id="ref-KB2006a"></a>Key, C. H. and Benson, N. C. (2006). *Landscape Assessment (LA): Sampling and Analysis Methods*. RMRS-GTR-164-CD. Fort Collins, CO: USDA Forest Service, Rocky Mountain Research Station. [research.fs.usda.gov/treesearch/24066](https://research.fs.usda.gov/treesearch/24066)

<a id="ref-Mic2026a"></a>Microsoft (2026). Planetary Computer: MODIS Burned Area Monthly. [planetarycomputer.microsoft.com/dataset/modis-64A1-061](https://planetarycomputer.microsoft.com/dataset/modis-64A1-061)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [River Floods](river-floods.md) · [Landslides](landslides.md)
