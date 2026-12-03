# Measured Speeds

## Speedtest by Ookla Open Data

Ookla's open data give global fixed broadband and mobile network performance on tiles of zoom level 16 of Web Mercator, about 610.8 m by 610.8 m at the equator: the download speed, upload speed and latency collected by the Speedtest applications for Android and iOS, averaged for each tile, from tests with GPS-quality location ([Ookla (2026)](#ref-Ook2026a)). The tiles start in the first quarter of 2019 and are updated shortly after each quarter. The function `ookla_tiles` of SmartRegions.jl reads the tiles of each quarter within a box, and the tab Measured Speeds of the panel Rural Accessibility and Connectivity gives the mean download, rural against urban, fixed and mobile, quarter by quarter.

## Fixed and Mobile Tiles

The mobile tiles hold the tests taken from mobile devices with a cellular connection, as 4G LTE or 5G NR, and the fixed tiles the tests taken from mobile devices with a non-cellular connection, as WiFi or ethernet ([Ookla (2026)](#ref-Ook2026a)). The tab Measured Speeds of Rural Accessibility and Connectivity reads both kinds, into the tables `fixed_tiles` and `mobile_tiles`.

## Averages of the Tests in a Tile

Each tile gives the average download and upload speeds and the average latency of all the tests performed in it in the quarter, the number of tests and the number of unique devices that contributed them ([Ookla (2026)](#ref-Ook2026a)). The tab Measured Speeds of Rural Accessibility and Connectivity averages the tiles' means weighted by their tests, so that a tile of many tests weighs more than one of a single test; the Next Step Tiles and Tests gives the tiles, tests and devices of each quarter, and Tests by Download Rate the tests of each year in tiles whose mean is below 8, 30 and 100 Mbit/s.

## Quadkeys of the Tile System

The Bing Maps Tile System cuts a Mercator map of the world into tiles at many levels of detail, and gives each tile a quadkey ([Microsoft (2018)](#ref-Mic2018a)). Ookla's tiles carry their quadkey, which identifies the same tile in every quarter ([Ookla (2026)](#ref-Ook2026a)). The function `quadkey` of SmartRegions.jl gives the quadkey of the tile that holds a point, and `ookla_tiles` selects the tiles of a box by the ranges of quadkeys of the level-10 tiles that cover it.

## Rural and Urban Tiles

The tab Measured Speeds of Rural Accessibility and Connectivity sets each tile in an urban cluster of the Degree of Urbanisation ([Dijkstra et al. (2021)](#ref-DFFKM...2021a)) when its centre lies in one, from the GHSL's population grid ([Schiavina, Freire and MacManus (2023)](#ref-SFM2023a)) with the function `urban_clusters` of SmartRegions.jl, and in the countryside otherwise. It gives the mean download of rural and urban tiles side by side, fixed and mobile, for the last twelve quarters, and the mean of the first and last years read.

## Licence and Attribution of the Tiles

Ookla's open data are licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International licence ([Ookla (2026)](#ref-Ook2026a)), and Ookla asks those who use them to state that Speedtest® by Ookla® Global Fixed and Mobile Network Performance Maps was accessed on a given day from AWS, that the work is based on their analysis of those maps for a given period, and that Ookla trademarks are used under licence and reprinted with permission. The tab Measured Speeds of Rural Accessibility and Connectivity keeps the tiles it reads in the folder ookla of the Folder.

## References

<a id="ref-DFFKM...2021a"></a>Dijkstra, L., Florczyk, A. J., Freire, S., Kemper, T., Melchiorri, M., Pesaresi, M. and Schiavina, M. (2021). Applying the Degree of Urbanisation to the Globe: A New Harmonised Definition Reveals a Different Picture of Global Urbanisation. *Journal of Urban Economics*, 125, 103312. [doi:10.1016/j.jue.2020.103312](https://doi.org/10.1016/j.jue.2020.103312)

<a id="ref-Mic2018a"></a>Microsoft (2018). Bing Maps Tile System. [learn.microsoft.com/en-us/bingmaps/articles/bing-maps-tile-system](https://learn.microsoft.com/en-us/bingmaps/articles/bing-maps-tile-system)

<a id="ref-Ook2026a"></a>Ookla (2026). Speedtest by Ookla Global Fixed and Mobile Network Performance Map Tiles. [github.com/teamookla/ookla-open-data](https://github.com/teamookla/ookla-open-data)

<a id="ref-SFM2023a"></a>Schiavina, M., Freire, S. and MacManus, K. (2023). GHS-POP R2023A - GHS population grid multitemporal (1975-2030). [doi:10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe](https://doi.org/10.2905/2ff68a52-5b5b-4a22-8f40-c41da8332cfe)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Fixed Broadband](fixed-broadband.md) · [Mobile Sites](mobile-sites.md)
