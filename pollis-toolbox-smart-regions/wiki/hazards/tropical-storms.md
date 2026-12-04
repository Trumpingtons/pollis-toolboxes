# Tropical Storms

## IBTrACS's Best Tracks

The International Best Track Archive for Climate Stewardship, IBTrACS, collects the historical best-track data of tropical cyclones from the Regional Specialized Meteorological Centers and other agencies, and combines them into one product: rather than selecting one track and intensity for each storm, it gives the mean position, the original intensities from the agencies and summary statistics ([Knapp et al. (2010)](#ref-KKLDN2010a)). Its version 4 spans the 1840s to the present, generally at 3-hour intervals, in files for each basin ([Knapp et al. (2019)](#ref-KDKKS2019a)), and the tab Tropical Storms of the panel Natural Hazards reads the file of the Basin with the function `ibtracs` of SmartRegions.jl.

## Storms That Passed Near a Place

The function `storms_near` of SmartRegions.jl keeps the storms of the seasons From to To whose main track has a position within the Radius of the place, with the least distance of a position from the place, its time, and the strongest wind and lowest pressure of the storm at the positions within the Radius. The tab Tropical Storms of Natural Hazards lists them at their closest approach; the wind is that of the storm, near its centre, not the wind that blew at the place.

## The Saffir-Simpson Hurricane Wind Scale

The Saffir-Simpson Hurricane Wind Scale is a 1 to 5 rating based only on a hurricane's maximum sustained wind speed; it does not take into account other hazards such as storm surge, rainfall flooding and tornadoes, and hurricanes of category 3 and higher are known as major hurricanes ([National Hurricane Center (2026)](#ref-NHC2026a)). The function `saffir_simpson` of SmartRegions.jl gives the category of a wind in knots, with a tropical storm and a tropical depression below category 1, and the tab Tropical Storms of Natural Hazards takes it from the wind of the agencies of the United States.

## How Often a Storm of Each Category Comes

The tab Tropical Storms of Natural Hazards counts the storms whose strongest category within the Radius was each category or more, divides them by the number of seasons to give the storms a season, and, taking the storms as a Poisson process, gives the number of seasons in which at least one comes on average. The Next Steps Storms by Month and Storms per Decade of Tropical Storms count them by the month of their closest approach and by decade.

## Two Winds of a Storm

IBTrACS keeps the original intensities of each agency, and Knapp et al. analyse the uncertainty of the tropical cyclone intensity record ([Knapp et al. (2010)](#ref-KKLDN2010a)). The function `ibtracs` of SmartRegions.jl reads two of them: the wind of the agency of the WMO in charge of the basin, averaged over its own period, and the 1-minute sustained wind of the agencies of the United States ([Knapp et al. (2019)](#ref-KDKKS2019a)); the Next Step The Winds of the WMO and of the United States of Tropical Storms of Natural Hazards puts them side by side for each storm.

## The Track of the Strongest Storm

The Next Step The Strongest Storm Near the Place of the tab Tropical Storms of Natural Hazards gives the positions of the storm with the strongest wind of the agencies of the United States within twice the Radius: the time, the distance from the place, both winds, the pressure and the nature of the storm at each, tropical, extratropical or other, as IBTrACS records it ([Knapp et al. (2019)](#ref-KDKKS2019a)). The Next Step Tracks on the Map draws the tracks of all the storms that passed within the Radius.

## References

<a id="ref-KDKKS2019a"></a>Knapp, K. R., Diamond, H. J., Kossin, J. P., Kruk, M. C. and Schreck, C. J. (2019). International Best Track Archive for Climate Stewardship (IBTrACS) Project, Version 4. [doi:10.25921/82ty-9e16](https://doi.org/10.25921/82ty-9e16)

<a id="ref-KKLDN2010a"></a>Knapp, K. R., Kruk, M. C., Levinson, D. H., Diamond, H. J. and Neumann, C. J. (2010). The International Best Track Archive for Climate Stewardship (IBTrACS): Unifying Tropical Cyclone Data. *Bulletin of the American Meteorological Society*, 91(3), 363–376. [doi:10.1175/2009bams2755.1](https://doi.org/10.1175/2009bams2755.1)

<a id="ref-NHC2026a"></a>National Hurricane Center (2026). Saffir-Simpson Hurricane Wind Scale. [www.nhc.noaa.gov/aboutsshws.php](https://www.nhc.noaa.gov/aboutsshws.php)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [River Floods](river-floods.md) · [Landslides](landslides.md)
