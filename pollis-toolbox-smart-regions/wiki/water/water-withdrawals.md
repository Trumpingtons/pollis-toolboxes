# Water Withdrawals

## The National Register of Water Withdrawals

Hub'Eau's API of water withdrawals gives the yearly volumes drawn directly from the water resource in France, by place and by category of use, from the national register of quantitative water withdrawals (BNPE) ([Hub'Eau (2026d)](#ref-Hub2026d)). Its references are water works, sets of technical devices that capture, store and carry water from a resource to a main use, and the points of withdrawal of each. The function `water_withdrawals` of SmartRegions.jl reads the works in a box with the volume of each year; the tab Water Withdrawals of Water Resources and Irrigation reads those within the Radius of the place.

## Volumes Built From Fees

The register's volumes come from the fees that the water agencies and offices levy on withdrawals: the volumes of uses exempt from the fee are not known, and small volumes are little known, those below 10,000 m³ not being declared for the fee ([Hub'Eau (2026d)](#ref-Hub2026d)). The tab Water Withdrawals of Water Resources and Irrigation sums the declared volumes, so a region with many small works, or with exempt uses, draws more than the tab shows; the Next Step Status of the Volumes counts the volumes by status and the works that have a volume in some years only.

## Uses and Sources of the Water

Each work of the register has a category of use and draws on a resource ([Hub'Eau (2026d)](#ref-Hub2026d)). The function `water_withdrawals` of SmartRegions.jl names the uses in English, as irrigation, drinking water, industry, energy or canals, and the sources as groundwater, surface water or coastal water. The tab Water Withdrawals of Water Resources and Irrigation gives the number of works and the volume of every year together for each use and source, and the volume of each year for irrigation, for drinking water and for the other uses; the Next Steps Volumes by Use and Works on the Map draw them.

## Irrigation and the Rain of the Season

The tabs Crop Water Need and Soil Water Balance of Water Resources and Irrigation compute by FAO-56 the water a crop uses beyond the rain, and the irrigation that would keep its root zone above the readily available water ([Allen et al. (1998)](#ref-APRS1998a)). The Next Step Irrigation and the Summer's Rain of Water Withdrawals sets the volume declared for irrigation each year beside ERA5's rain of April to September at the place ([Hersbach et al. (2020)](#ref-HBBHH...2020a)), with the correlation of the two over the years. The register gives volumes by work and year, not the area irrigated or the crops grown.

## References

<a id="ref-APRS1998a"></a>Allen, R. G., Pereira, L. S., Raes, D. and Smith, M. (1998). *Crop Evapotranspiration: Guidelines for Computing Crop Water Requirements*. Rome: FAO Irrigation and Drainage Paper 56. [www.fao.org/4/x0490e/x0490e00.htm](https://www.fao.org/4/x0490e/x0490e00.htm)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-Hub2026d"></a>Hub'Eau (2026d). API Prélèvements en eau. [hubeau.eaufrance.fr/page/api-prelevements-eau](https://hubeau.eaufrance.fr/page/api-prelevements-eau)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Soil Water Balance](soil-water-balance.md) · [Low Flows](low-flows.md)
