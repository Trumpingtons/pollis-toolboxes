# Drought Index

## The Standardised Precipitation Index

McKee, Doesken and Kleist set the time scale, the probability and the deficit of precipitation among the practical issues of any analysis of drought, and developed the Standardised Precipitation Index (SPI) for them in 1993 ([McKee, Doesken and Kleist (1993)](#ref-MDK1993a)). The SPI is based on the probability of the precipitation over a time scale, its only input: the long record of precipitation is fitted to a probability distribution, which is transformed into a normal distribution, so that positive values indicate precipitation above the median and negative values below it ([Svoboda, Hayes and Wood (2012)](#ref-SHW2012a)). The tab Drought Index of Water Resources and Irrigation computes it for every month since 1981 from ERA5's rain at the place, with the function `precipitation_spi` of SmartRegions.jl.

## Time Scales of the Index

McKee and colleagues computed the SPI for time scales of 3, 6, 12, 24 and 48 months, as the moisture of the soil responds to a shortfall of precipitation over a short time and groundwater, the flow of rivers and reservoirs over longer times ([Svoboda, Hayes and Wood (2012)](#ref-SHW2012a)). The Scale of Drought Index in Water Resources and Irrigation sums the rain over 1, 3, 6 or 12 months ending in each month, so a 3-month index of February sets the rain of December, January and February against that of the same three months in other years; the first months of the series, which have fewer months behind them than the Scale, have no index.

## The Gamma Distribution

Thom discussed the gamma distribution, which has several applications in meteorology, showed that its maximum likelihood estimators are jointly sufficient, and gave a simple approximation of the likelihood solutions ([Thom (1958)](#ref-Tho1958a)). Lloyd-Hughes and Saunders tested the probability transformation of the SPI assuming normal, log-normal and gamma statistics for precipitation in a drought climatology of Europe ([Lloyd-Hughes and Saunders (2002)](#ref-LS2002a)). The function `precipitation_spi` of SmartRegions.jl fits a gamma distribution to the sums ending in each calendar month by Thom's approximation (the function `gamma_parameters`), sets apart the share of sums of zero, which a gamma distribution cannot give, and turns the probability of each sum into the value of a standard normal of the same probability.

## The Period of Reference

The SPI needs at least 30 years of continuous monthly precipitation, and longer records are preferable; its values change as the period of record grows ([Svoboda, Hayes and Wood (2012)](#ref-SHW2012a)). The tab Drought Index of Water Resources and Irrigation fits the distributions on the thirty years from 1991 to 2020 and applies them to every month since 1981, so that the index of a month does not change as later months are added.

## Classes of the Index

McKee and colleagues classed the SPI from extremely wet, at 2 or more, to extremely dry, at -2 or less, with the classes very wet, moderately wet, near normal, moderately dry and severely dry between ([Svoboda, Hayes and Wood (2012)](#ref-SHW2012a)). As the SPI is standardised, a value in the class of extreme drought is expected about 2.3% of the time, as from a normal distribution ([Svoboda, Hayes and Wood (2012)](#ref-SHW2012a)). The tab Drought Index of Water Resources and Irrigation gives the class of each of the last 24 months, and the Next Step SPI Since 1981 draws the index of every month.

## Dry Spells

A drought event, by the criteria of McKee and colleagues, occurs any time the SPI is continuously negative and reaches -1 or less, and ends when the SPI becomes positive; the positive sum of the SPI over its months is its magnitude ([Svoboda, Hayes and Wood (2012)](#ref-SHW2012a)). The tab Drought Index of Water Resources and Irrigation counts the dry spells since 1981 by these criteria and gives the longest; the Next Step Dry Spells lists each with its months, lowest index and magnitude, and Four Scales Side by Side gives the index of 1, 3, 6 and 12 months for the last twelve months.

## References

<a id="ref-LS2002a"></a>Lloyd-Hughes, B. and Saunders, M. A. (2002). A Drought Climatology for Europe. *International Journal of Climatology*, 22(13), 1571–1592. [doi:10.1002/joc.846](https://doi.org/10.1002/joc.846)

<a id="ref-MDK1993a"></a>McKee, T. B., Doesken, N. J. and Kleist, J. (1993). The Relationship of Drought Frequency and Duration to Time Scales. *Proceedings of the 8th Conference on Applied Climatology*, 179–184.

<a id="ref-SHW2012a"></a>Svoboda, M., Hayes, M. and Wood, D. (2012). *Standardized Precipitation Index User Guide*. Geneva: WMO-No. 1090. [library.wmo.int/idurl/4/39629](https://library.wmo.int/idurl/4/39629)

<a id="ref-Tho1958a"></a>Thom, H. C. S. (1958). A Note on the Gamma Distribution. *Monthly Weather Review*, 86(4), 117–122. [doi:10.1175/1520-0493(1958)086<0117:anotgd>2.0.co;2](https://doi.org/10.1175/1520-0493(1958)086<0117:anotgd>2.0.co;2)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Crop Evapotranspiration](crop-evapotranspiration.md) · [Groundwater Trends](groundwater-trends.md)
