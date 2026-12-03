# Urban Runoff

## Urban Land and the Runoff of Storms

Leopold summarised, for planners, the effects of urbanisation on hydrology ([Leopold (1968)](#ref-Leo1968a)). Walsh and colleagues described the urban stream syndrome, the consistently observed ecological degradation of streams draining urban land, whose symptoms include a flashier hydrograph, and ascribed most of its impacts to urban stormwater runoff delivered to streams by hydraulically efficient drainage systems ([Walsh et al. (2005)](#ref-WRFCG...2005a)). Urban Runoff measures how an urban stream answers the storms of a year: how much of their rain runs off, how quickly, and with what curve number.

## The Environment Agency's Hydrology Data

The Environment Agency's Hydrology API gives the gauging stations of England, with their catchment areas and positions, and the readings of river flow every 15 minutes, of rainfall in each 15 minutes, and daily statistics, each reading with a quality grade: Good, Estimated, Suspect, Unchecked or Missing ([Environment Agency (2026a)](#ref-EA2026a)). The function `hydrology_stations` of SmartRegions.jl writes the stations near a point to the table `gauges`, and `hydrology_readings` writes the readings of a measure of one or more stations for a period to a table named after the measure: `flow`, `rainfall` or `daily_flow`. Urban Runoff takes the flow gauge nearest the Longitude and Latitude, within 3 km, and the mean of the Rain Gauges nearest it that were open through the Year, within 15 km.

## Storms and Their Quickflow

The function `storm_events` divides the rain into storms: runs of rain separated by at least Dry Hours without rain, with at least Least Rain mm. For each, it gives the start, the end, the depth, the largest intensity in mm an hour and its time, and the centroid of the rain. The function `event_quickflow` separates the quickflow of a storm by the line of Hewlett and Hibbert, which rises from the flow at the start of the storm by 0.05 cubic feet a second a square mile of catchment an hour ([Hewlett and Hibbert (1967)](#ref-HH1967a)), until the flow falls back to it, at most 48 hours after the end of the storm. The quickflow above the line, divided by the catchment area, is a depth in mm, and divided by the rain of the storm, the runoff coefficient. The lag is the time from the most intense 15 minutes of rain to the peak of the flow.

## The Curve Number of a Storm

The Soil Conservation Service's Technical Release 55 gives the runoff Q of a storm of rain P, both in depth, as Q = (P − Ia)² / (P − Ia + S), with the initial abstraction Ia = 0.2S, and the potential maximum retention S from the curve number CN, a number from 0 to 100 that depends on the soils and the cover of the catchment: S = 1000/CN − 10 in inches ([Soil Conservation Service (1986)](#ref-SCS1986a)). Hawkins gave S from a storm's rain and runoff, S = 5[P + 2Q − (4Q² + 5PQ)^½], and so its curve number ([Hawkins (1993)](#ref-Haw1993a)); the function `curve_number` computes it in mm, and `curve_runoff` gives the runoff of a rain at a curve number. Runoff Against Rain draws each storm's quickflow against its rain with the runoff at the median curve number.

## Curve Numbers Matched by Rank

Hawkins determined curve numbers from rainfall and runoff matched by rank, the largest rain with the largest runoff and so on, which preserves the matching of return periods between the rainfalls and the runoffs; a secondary trend of the curve number with the rain usually emerges, in three patterns he called complacent, standard and violent ([Hawkins (1993)](#ref-Haw1993a)). The standard and violent patterns lead to a constant curve number for large storms; the complacent pattern does not lead to a stable curve number. Curve Numbers by Rank gives the curve numbers of the storms matched by rank, their median, and the runoff of storms of 10 to 80 mm at that median over the catchment.

## Baseflow Index and Flashiness

Nathan and McMahon evaluated a digital filter for separating baseflow from the daily flows of 186 catchments, the filter of Lyne and Hollick, qf(t) = α qf(t−1) + (1 + α)/2 [q(t) − q(t−1)], with α = 0.925 and three passes ([Nathan and McMahon (1990)](#ref-NM1990a); [Lyne and Hollick (1979)](#ref-LH1979a)); the baseflow index is the baseflow's share of the flow, computed by the function `baseflow_index`. Baker and colleagues proposed a flashiness index based on mean daily flows: the sum of the absolute values of day-to-day changes in mean daily flow divided by the total flow of the period; it has low interannual variability and tends to decrease with increasing watershed area ([Baker et al. (2004)](#ref-BRLK2004a)). The function `flashiness` computes it. Baseflow and Flashiness by Year gives both for each of the ten years to the Year, from the daily mean flows of the gauge.

## References

<a id="ref-BRLK2004a"></a>Baker, D. B., Richards, R. P., Loftus, T. T. and Kramer, J. W. (2004). A new flashiness index: characteristics and applications to midwestern rivers and streams. *Journal of the American Water Resources Association*, 40(2), 503–522. [doi:10.1111/j.1752-1688.2004.tb01046.x](https://doi.org/10.1111/j.1752-1688.2004.tb01046.x)

<a id="ref-EA2026a"></a>Environment Agency (2026a). Hydrology API. [environment.data.gov.uk/hydrology/doc/reference](https://environment.data.gov.uk/hydrology/doc/reference)

<a id="ref-Haw1993a"></a>Hawkins, R. H. (1993). Asymptotic Determination of Runoff Curve Numbers from Data. *Journal of Irrigation and Drainage Engineering*, 119(2), 334–345. [doi:10.1061/(ASCE)0733-9437(1993)119:2(334)](https://doi.org/10.1061/(ASCE)0733-9437(1993)119:2(334))

<a id="ref-HH1967a"></a>Hewlett, J. D. and Hibbert, A. R. (1967). Factors affecting the response of small watersheds to precipitation in humid areas. In Sopper, W. E. and Lull, H. W. (eds.), *Forest Hydrology*, 275–290. Oxford: Pergamon Press.

<a id="ref-Leo1968a"></a>Leopold, L. B. (1968). *Hydrology for urban land planning: A guidebook on the hydrologic effects of urban land use*. Circular 554. Washington, DC: U.S. Geological Survey. [doi:10.3133/cir554](https://doi.org/10.3133/cir554)

<a id="ref-LH1979a"></a>Lyne, V. and Hollick, M. (1979). Stochastic time-variable rainfall-runoff modelling. *Institute of Engineers Australia National Conference*, Perth, 89–93.

<a id="ref-NM1990a"></a>Nathan, R. J. and McMahon, T. A. (1990). Evaluation of automated techniques for base flow and recession analyses. *Water Resources Research*, 26(7), 1465–1473. [doi:10.1029/WR026i007p01465](https://doi.org/10.1029/WR026i007p01465)

<a id="ref-SCS1986a"></a>Soil Conservation Service (1986). *Urban Hydrology for Small Watersheds*. Technical Release 55. Washington, DC: United States Department of Agriculture. [www.nrcs.usda.gov/sites/default/files/2022-10/tr55.pdf](https://www.nrcs.usda.gov/sites/default/files/2022-10/tr55.pdf)

<a id="ref-WRFCG...2005a"></a>Walsh, C. J., Roy, A. H., Feminella, J. W., Cottingham, P. D., Groffman, P. M. and Morgan, R. P. (2005). The urban stream syndrome: current knowledge and the search for a cure. *Journal of the North American Benthological Society*, 24(3), 706–723. [doi:10.1899/04-028.1](https://doi.org/10.1899/04-028.1)

## See Also
- [Overview](overview.md) · [River Levels](river-levels.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
