# Vegetation Indices

## Sentinel-2

Sentinel-2 is the European Space Agency's mission of systematic, high-resolution multispectral imagery of the land, whose Multi Spectral Instrument has 13 spectral bands from the visible and near infrared to the short-wave infrared, at 10 m to 60 m depending on the band, with a field of view of 290 km ([Drusch et al. (2012)](#ref-DDCCF...2012a)). With its two satellites, Sentinel-2A and Sentinel-2B, it images the same area every 5 days or less ([Main-Knorn et al. (2017)](#ref-MPLDM...2017a)). The tabs Crop Vigour and Management Zones of Precision Agriculture read its red band (B04) and near-infrared band (B08), of 10 m, and its red-edge band (B05), of 20 m.

## The Level-2A Product and the Scene Classification

Sen2Cor corrects the Level-1C top-of-atmosphere reflectance of Sentinel-2 for the effects of the atmosphere, to deliver the Level-2A bottom-of-atmosphere reflectance, with a scene classification map among its outputs ([Main-Knorn et al. (2017)](#ref-MPLDM...2017a)). The tabs Crop Vigour and Management Zones of Precision Agriculture count a cell of the field as clear when the scene classification calls it vegetation or not vegetated, and leave out the cells it calls cloud, cloud shadow, cirrus, snow, water, or no data.

## Earth Search

Earth Search is Element 84's catalogue of the Sentinel-2 archive on Amazon Web Services, searched without an account ([Element 84 (2026)](#ref-E2026a)). The function `sentinel2_scenes` of SmartRegions.jl finds the Level-2A scenes over the field from the From date to the To date with no more than the Scene Cloud over the whole scene, and the function `field_pixels` reads, from each scene's Cloud-Optimised GeoTIFFs, only the window of the field, in the scene's own grid. The tabs Crop Vigour and Management Zones of Precision Agriculture keep the field's cells of each scene in the folder agriculture, so a second run reads no image again.

## The Normalised Difference Vegetation Index

Tucker compared linear combinations of red and near-infrared radiances with the biomass, leaf water and chlorophyll of a grass canopy, and found the vegetation index, the difference of the near-infrared and red divided by their sum, sensitive to the amount of photosynthetically active vegetation ([Tucker (1979)](#ref-Tuc1979a)). The tab Crop Vigour of Precision Agriculture computes it for each cell of 10 m of the field from the bands B08 and B04, and gives for each clear date its mean, its 10th and 90th percentiles and its coefficient of variation over the field's clear cells.

## The Red-Edge Index

Gitelson and Merzlyak related the reflectance of leaves near 700 nm, on the steep rise of reflectance between red and near infrared called the red edge, to their chlorophyll content ([Gitelson and Merzlyak (1994)](#ref-GM1994a)). The tab Crop Vigour of Precision Agriculture computes a normalised difference of the near-infrared band B08 and the red-edge band B05 of Sentinel-2, centred near 705 nm, as it computes the NDVI with the red band, and shows it beside the NDVI. The band B05 has cells of 20 m, so each cell of 10 m takes the value of the cell of 20 m that holds its centre.

## A Field's Vigour Through a Season

Mulla describes how imagery taken many times a season serves the management of soils, crops and pests in near real time ([Mulla (2013)](#ref-Mul2013a)). The tab Crop Vigour of Precision Agriculture gives the NDVI of the field at every date on which at least the Clear Share of its cells are clear, one scene a day where two tiles of Sentinel-2 meet, and the date of its peak; the Next Step Vigour Through the Season draws the series, and NDVI Map at the Peak maps the cells on that date.

## Weak Parts of a Field

A cell of low NDVI on one date may be a passing effect, a shadow or a wet patch, and a cell low on most dates is a part of the field that is weaker through the season. The Next Step Weak Cells at the Peak of Crop Vigour in Precision Agriculture counts the cells below 90% of the field's median NDVI on the date of the peak, and, of them, those below the field's median on three quarters or more of the clear dates on which they were seen.

## Reflectance from Stored Integers

The bands of the Level-2A product are stored as integers, which Earth Search's catalogue turns into reflectance by a scale and an offset given for each scene ([Element 84 (2026)](#ref-E2026a)). The function `field_pixels` of SmartRegions.jl multiplies the integers of the window by the scale and adds the offset only when no valid integer of the bands in the window lies below it, since a reflectance below zero is not possible; the wiki Diagnostics of Precision Agriculture describes why.

## References

<a id="ref-DDCCF...2012a"></a>Drusch, M., Del Bello, U., Carlier, S., Colin, O., Fernandez, V., Gascon, F., Hoersch, B., Isola, C., Laberinti, P., Martimort, P., Meygret, A., Spoto, F., Sy, O., Marchese, F. and Bargellini, P. (2012). Sentinel-2: ESA's Optical High-Resolution Mission for GMES Operational Services. *Remote Sensing of Environment*, 120, 25––36. [doi:10.1016/j.rse.2011.11.026](https://doi.org/10.1016/j.rse.2011.11.026)

<a id="ref-E2026a"></a>Element 84 (2026). Earth Search: Sentinel-2 Level-2A. [element84.com/earth-search](https://element84.com/earth-search/)

<a id="ref-GM1994a"></a>Gitelson, A. and Merzlyak, M. N. (1994). Spectral Reflectance Changes Associated with Autumn Senescence of Aesculus hippocastanum L. and Acer platanoides L. Leaves. Spectral Features and Relation to Chlorophyll Estimation. *Journal of Plant Physiology*, 143(3), 286–292. [doi:10.1016/s0176-1617(11)81633-0](https://doi.org/10.1016/s0176-1617(11)81633-0)

<a id="ref-MPLDM...2017a"></a>Main-Knorn, M., Pflug, B., Louis, J., Debaecker, V., Müller-Wilm, U. and Gascon, F. (2017). Sen2Cor for Sentinel-2. *Proceedings of SPIE, Image and Signal Processing for Remote Sensing XXIII*, 1042704. [doi:10.1117/12.2278218](https://doi.org/10.1117/12.2278218)

<a id="ref-Mul2013a"></a>Mulla, D. J. (2013). Twenty five years of remote sensing in precision agriculture: Key advances and remaining knowledge gaps. *Biosystems Engineering*, 114(4), 358–371. [doi:10.1016/j.biosystemseng.2012.08.009](https://doi.org/10.1016/j.biosystemseng.2012.08.009)

<a id="ref-Tuc1979a"></a>Tucker, C. J. (1979). Red and photographic infrared linear combinations for monitoring vegetation. *Remote Sensing of Environment*, 8(2), 127––150. [doi:10.1016/0034-4257(79)90013-0](https://doi.org/10.1016/0034-4257(79)90013-0)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Management Zones](management-zones.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
