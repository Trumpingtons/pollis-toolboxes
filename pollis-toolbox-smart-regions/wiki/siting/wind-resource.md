# Wind Resource

## ERA5's Hourly Wind

ERA5, the reanalysis of ECMWF in the Copernicus Climate Change Service, has a horizontal resolution of 31 km and hourly output throughout, and its comparison with radiosonde and PILOT data shows an improved fit for wind in the troposphere over ERA-Interim ([Hersbach et al. (2020)](#ref-HBBHH...2020a)). Open-Meteo's Historical Weather API serves it on a grid of 0.25° from 1940, updated daily with 5 days delay ([Open-Meteo (2026)](#ref-Ope2026b)). The function `era5_hourly` of SmartRegions.jl reads the wind at 10 m and 100 m and its direction at 100 m, and the tab Wind Resource of the panel Renewable Energy Siting takes the hours from From to To.

## The Weibull Distribution

The Weibull function represents the frequency distribution of wind speed by a scale factor c and a shape factor k, and gives smaller root-mean-square errors than the square-root-normal distribution when fitting observed distributions; Justus et al. present methods of estimating the two parameters from simple wind statistics ([Justus et al. (1978)](#ref-JHMG1978a)). The function `weibull_fit` of SmartRegions.jl, with `method = :moments`, estimates them from the mean and standard deviation of the speeds by their empirical formula, and the tab Wind Resource of Renewable Energy Siting gives both parameters at 100 m.

## Maximum Likelihood

Seguro and Lambert compare the maximum likelihood method, a modified maximum likelihood method and the graphical method of estimating the parameters of the Weibull distribution, and recommend maximum likelihood for time series of wind speed ([Seguro and Lambert (2000)](#ref-SL2000a)). The function `weibull_fit` of SmartRegions.jl iterates it, leaving out the calm hours, and the tab Wind Resource of Renewable Energy Siting gives its parameters beside those of the moments; the Next Step The Fit Against the Hours compares both with the share of the hours at each speed.

## Wind Power Density

Peterson and Hennessey estimate the wind power potential of a site by its mean wind power density ([Peterson and Hennessey (1978)](#ref-PH1978a)). The function `wind_power_density` of SmartRegions.jl gives it, the mean power of the wind through a square metre across it in W/m², for air of 1.225 kg/m³, from the cubes of the hourly speeds or from a Weibull distribution, and the tab Wind Resource of Renewable Energy Siting gives both at 100 m.

## From 100 m to the Hub

Peterson and Hennessey found the mean wind power density not particularly sensitive to the roughness length or the exponent of a power law within their likely range, and suggest an exponent of 1/7 for realistic but conservative estimates when the profile is not measured ([Peterson and Hennessey (1978)](#ref-PH1978a)). The tab Wind Resource of Renewable Energy Siting takes the exponent of the power law from the mean speeds at 10 m and at 100 m of ERA5 and raises the speeds at 100 m to the height of the turbine's hub.

## A Turbine's Power Curve

NREL's turbine-models is an archive of the power curves and technical data of turbine models already in the public domain ([Duffy (2020)](#ref-Duf2020a)); among them is the land-based reference turbine of IEA Wind Task 37, of 3.4 MW, a rotor of 130 m and a hub of 110 m ([Bortolotti et al. (2019)](#ref-BCDMS...2019a)). The function `turbine_output` of SmartRegions.jl reads the power at each hour's speed at the hub from the curve, and the tab Wind Resource of Renewable Energy Siting gives its mean over the rated power, the gross capacity factor; the Next Step Every Turbine Here gives every turbine offered, each at its own hub.

## References

<a id="ref-BCDMS...2019a"></a>Bortolotti, P., Canet Tarres, H., Dykes, K., Merz, K., Sethuraman, L., Verelst, D. and Zahle, F. (2019). *IEA Wind TCP Task 37: Systems Engineering in Wind Energy - WP2.1 Reference Wind Turbines*. NREL/TP-5000-73492. Golden, CO: National Renewable Energy Laboratory. [doi:10.2172/1529216](https://doi.org/10.2172/1529216)

<a id="ref-Duf2020a"></a>Duffy, P. (2020). turbine-models: NLR Wind Turbine Power Curve Archive. [doi:10.11578/dc.20210112.1](https://doi.org/10.11578/dc.20210112.1)

<a id="ref-HBBHH...2020a"></a>Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., Muñoz-Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., Hogan, R. J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F., Villaume, S. and Thépaut, J.-N. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999–2049. [doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

<a id="ref-JHMG1978a"></a>Justus, C. G., Hargraves, W. R., Mikhail, A. and Graber, D. (1978). Methods for Estimating Wind Speed Frequency Distributions. *Journal of Applied Meteorology*, 17(3), 350–353. [doi:10.1175/1520-0450(1978)017<0350:mfewsf>2.0.co;2](https://doi.org/10.1175/1520-0450(1978)017<0350:mfewsf>2.0.co;2)

<a id="ref-Ope2026b"></a>Open-Meteo (2026). Historical Weather API. [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api)

<a id="ref-PH1978a"></a>Peterson, E. W. and Hennessey, J. P. (1978). On the Use of Power Laws for Estimates of Wind Power Potential. *Journal of Applied Meteorology*, 17(3), 390–394. [doi:10.1175/1520-0450(1978)017<0390:otuopl>2.0.co;2](https://doi.org/10.1175/1520-0450(1978)017<0390:otuopl>2.0.co;2)

<a id="ref-SL2000a"></a>Seguro, J. V. and Lambert, T. W. (2000). Modern Estimation of the Parameters of the Weibull Wind Speed Distribution for Wind Energy Analysis. *Journal of Wind Engineering and Industrial Aerodynamics*, 85(1), 75–84. [doi:10.1016/s0167-6105(99)00122-1](https://doi.org/10.1016/s0167-6105(99)00122-1)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Complementarity](complementarity.md)
