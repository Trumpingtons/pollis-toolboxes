# Recent Change

## Change Detection by Image Differencing

Image differencing, principal component analysis and post-classification comparison are the most common methods of change detection, and different algorithms have their own merits ([Lu et al. (2004)](#ref-LMBM2004a)); various procedures of change detection produce different maps of change even in the same environment ([Singh (1989)](#ref-Sin1989a)). The tab Recent Change of the panel Land Cover Change differences the NDVI of two seasons, a change that the annual maps of land cover may not have reached yet.

## The NDVI

Tucker found the vegetation index, the difference of the infrared and red radiances divided by their sum, sensitive to the amount of photosynthetically active vegetation ([Tucker (1979)](#ref-Tuc1979a)). The function `season_ndvi` of SmartRegions.jl computes it from the red and near-infrared bands of Sentinel-2, and the tab Recent Change of Land Cover Change counts the cells whose median is the Vegetated NDVI or more as vegetated in each season.

## Sentinel-2 Level-2A Scenes

Sentinel-2 carries the Multi Spectral Instrument, with 13 spectral bands from the visible to the short-wave infrared at 10 m to 60 m ([Drusch et al. (2012)](#ref-DDCCF...2012a)), and its constellation of two satellites images the same area every 5 days or less; Sen2Cor corrects its scenes for the atmosphere into the bottom-of-atmosphere reflectance of Level-2A, with a Scene Classification map ([Main-Knorn et al. (2017)](#ref-MPLDM...2017a)). The function `season_ndvi` of SmartRegions.jl reads the scenes of Earth Search ([Element 84 (2026)](#ref-E2026a)) acquired in the months with no more than 30% of cloud.

## The Median of the Clear Days

The function `season_ndvi` of SmartRegions.jl keeps each cell on a scene only where the Scene Classification map classes it as vegetation or not vegetated ([Main-Knorn et al. (2017)](#ref-MPLDM...2017a)), once a day where the scenes of two tiles overlap, and takes the median of its NDVI over those days. The tab Recent Change of Land Cover Change gives the scenes, the days and the median days each cell was seen clearly in each season, and the Next Step Scenes and Clear Views the scenes of each day.

## Greening and Loss of Vegetation

The tab Recent Change of Land Cover Change counts as greened the cells whose median NDVI rose by the Change of NDVI or more from the first season to the second, and as having lost vegetation those whose median fell by as much. The Next Step NDVI Change on the Map draws them, and What Was There Before gives their class in Impact Observatory's map of the first year ([Impact Observatory, Microsoft and Esri (2026)](#ref-IME2026a)), or of the nearest year it has.

## References

<a id="ref-DDCCF...2012a"></a>Drusch, M., Del Bello, U., Carlier, S., Colin, O., Fernandez, V., Gascon, F., Hoersch, B., Isola, C., Laberinti, P., Martimort, P., Meygret, A., Spoto, F., Sy, O., Marchese, F. and Bargellini, P. (2012). Sentinel-2: ESA's Optical High-Resolution Mission for GMES Operational Services. *Remote Sensing of Environment*, 120, 25–36. [doi:10.1016/j.rse.2011.11.026](https://doi.org/10.1016/j.rse.2011.11.026)

<a id="ref-E2026a"></a>Element 84 (2026). Earth Search: Sentinel-2 Level-2A. [element84.com/earth-search](https://element84.com/earth-search/)

<a id="ref-IME2026a"></a>Impact Observatory, Microsoft and Esri (2026). 10m Annual Land Use Land Cover (9-class) V2. [planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02)

<a id="ref-LMBM2004a"></a>Lu, D., Mausel, P., Brondízio, E. and Moran, E. (2004). Change Detection Techniques. *International Journal of Remote Sensing*, 25(12), 2365–2401. [doi:10.1080/0143116031000139863](https://doi.org/10.1080/0143116031000139863)

<a id="ref-MPLDM...2017a"></a>Main-Knorn, M., Pflug, B., Louis, J., Debaecker, V., Müller-Wilm, U. and Gascon, F. (2017). Sen2Cor for Sentinel-2. *Proceedings of SPIE, Image and Signal Processing for Remote Sensing XXIII*, 1042704. [doi:10.1117/12.2278218](https://doi.org/10.1117/12.2278218)

<a id="ref-Sin1989a"></a>Singh, A. (1989). Review Article: Digital Change Detection Techniques Using Remotely-Sensed Data. *International Journal of Remote Sensing*, 10(6), 989–1003. [doi:10.1080/01431168908903939](https://doi.org/10.1080/01431168908903939)

<a id="ref-Tuc1979a"></a>Tucker, C. J. (1979). Red and photographic infrared linear combinations for monitoring vegetation. *Remote Sensing of Environment*, 8(2), 127–150. [doi:10.1016/0034-4257(79)90013-0](https://doi.org/10.1016/0034-4257(79)90013-0)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Land Cover Accounts](land-cover-accounts.md)
