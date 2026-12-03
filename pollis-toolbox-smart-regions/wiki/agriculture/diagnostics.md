# Precision Agriculture — Diagnostics

## Parcels Crossing the Edge of the Square

The tab Crop Parcels of Precision Agriculture reads the parcels of the Registre parcellaire graphique that cross a square around the place ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)), and counts each parcel whole, also when part of it lies outside the square. The Next Step Parcel Sizes gives the number of parcels that cross the edge and their land, which the totals of the tab include.

## Parcels That Change from Year to Year

Parcels of the Registre parcellaire graphique are redrawn each year, and their identifiers belong to the year ([Institut national de l'information géographique et forestière (2026)](#ref-IGN2026c)). In the tab Crop Rotation of Precision Agriculture a point near the edge of a field can fall in a neighbouring parcel in one year and not in another, and its sequence then mixes two fields. A finer Spacing gives more points near edges; the Next Step Years Without a Crop counts the points by the years with a crop, and the points that gained or lost one between the first and last year.

## Scenes Seen Through Cloud

The cloud of a Sentinel-2 scene in Earth Search's catalogue is the cloud of the whole tile ([Element 84 (2026)](#ref-E2026a)), not of the field: a cloudy tile may leave the field clear, and a nearly clear tile may have a cloud over it. The tabs Crop Vigour and Management Zones of Precision Agriculture therefore read the scene classification of the field's own cells ([Main-Knorn et al. (2017)](#ref-MPLDM...2017a)) and keep a date only when at least the Clear Share of them are vegetation or not vegetated. The Next Step Clear Cells of Each Scene of Crop Vigour gives each scene's cloud, the field's clear share and whether the scene was used.

## Two Tiles on One Day

Sentinel-2 images the land in tiles that overlap, and a field near the edge of two tiles is in two scenes of the same day; a scene may also be in Earth Search's catalogue twice, processed twice ([Element 84 (2026)](#ref-E2026a)). The tabs Crop Vigour and Management Zones of Precision Agriculture keep one scene a day, the first clear one, and the Next Step Clear Cells of Each Scene marks the others same day.

## Offsets of Reflectance That the Integers Do Not Carry

Earth Search's catalogue gives for each Sentinel-2 scene the scale and offset that turn its stored integers into reflectance ([Element 84 (2026)](#ref-E2026a)). Some scenes declare an offset of −0.1, that is 1,000 stored, that their integers do not carry: the same day's scene of the overlapping tile, without the offset, has the same integers, and with the offset the red reflectance of green crops would be below zero and the NDVI above 1. The function `field_pixels` of SmartRegions.jl therefore adds the offset only when no valid integer of the bands in the field's window lies below it. The NDVI of the tab Crop Vigour of Precision Agriculture, a ratio, would otherwise be wrong by much more than the reflectances.

## Cells Clear on Every Date

The tab Management Zones of Precision Agriculture clusters the cells that are clear on every date kept, so that each has an NDVI at every date. A cell under a passing cloud on one date is left out, though the date is kept; the Next Step Cells Between Zones gives how many cells were left out. A higher Clear Share keeps fewer dates and leaves out fewer cells.

## Degree-Days from a Reanalysis Cell

NASA POWER's daily temperature and rain come from the MERRA-2 reanalysis on cells of 0.5° of latitude by 0.625° of longitude ([NASA Langley Research Center (2026)](#ref-NASA2026b)), about 55 km by 45 km in France. The tab Growing Season of Precision Agriculture gives the weather of the region, not of the field: frost in a hollow or rain from a local storm is not in it. The Next Step Days Without Data counts the days of the season and of the thirty normal years without a temperature.

## SoilGrids Cells and Their Quantiles

SoilGrids predicts each property on cells of 250 m ([Poggio et al. (2021)](#ref-PSBHK...2021a)), of 6.25 ha each, and the tab Soil of the Field of Precision Agriculture reads the cells of the box around the field, not only those within it. The 0.05 and 0.95 quantiles of the predictions are often far apart, much farther than the means of neighbouring cells differ: the Next Step Uncertainty of the Predictions gives both, and the means read best as the soil of the area rather than a measurement of the field.

## References

<a id="ref-E2026a"></a>Element 84 (2026). Earth Search: Sentinel-2 Level-2A. [element84.com/earth-search](https://element84.com/earth-search/)

<a id="ref-IGN2026c"></a>Institut national de l'information géographique et forestière (2026). Registre parcellaire graphique (RPG). [geoservices.ign.fr/rpg](https://geoservices.ign.fr/rpg)

<a id="ref-MPLDM...2017a"></a>Main-Knorn, M., Pflug, B., Louis, J., Debaecker, V., Müller-Wilm, U. and Gascon, F. (2017). Sen2Cor for Sentinel-2. *Proceedings of SPIE, Image and Signal Processing for Remote Sensing XXIII*, 1042704. [doi:10.1117/12.2278218](https://doi.org/10.1117/12.2278218)

<a id="ref-NASA2026b"></a>NASA Langley Research Center (2026). POWER: Prediction Of Worldwide Energy Resources, Daily API. [power.larc.nasa.gov/docs/services/api/temporal/daily](https://power.larc.nasa.gov/docs/services/api/temporal/daily/)

<a id="ref-PSBHK...2021a"></a>Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E. and Rossiter, D. (2021). SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty. *SOIL*, 7(1), 217–240. [doi:10.5194/soil-7-217-2021](https://doi.org/10.5194/soil-7-217-2021)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Declared Parcels](declared-parcels.md) · [Crop Rotation](crop-rotation.md) · [Vegetation Indices](vegetation-indices.md) · [Management Zones](management-zones.md) · [Degree-Days and Soil](degree-days-and-soil.md) · [Decision Guide](decision-guide.md)
