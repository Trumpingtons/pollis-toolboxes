# Earthquakes

## FDSN Event Web Services

The FDSN web service specifications define RESTful interfaces for common FDSN data types, a baseline of compatibility that lets request tools work with any data center implementing them, among them fdsnws-event for event parameters ([International Federation of Digital Seismograph Networks (2026)](#ref-IFDSN2026a)). The tab Earthquakes of the panel Natural Hazards reads the events within the Radius of a place with the function `fdsn_events` of SmartRegions.jl, from one of three services chosen by Catalogue.

## Three Catalogues

ISIDe holds the parameters of the earthquakes located by INGV's surveillance service in the Italian region since January 1985 ([ISIDe Working Group (2007)](#ref-IWG2007a)); the ANSS Comprehensive Earthquake Catalog, ComCat, holds earthquake source parameters contributed by seismic networks around the world ([U.S. Geological Survey (2017)](#ref-USGS2017a)); and the EMSC's Seismic Portal implements fdsnws-event for the EMSC's catalogue, under CC BY 4.0 ([European-Mediterranean Seismological Centre (2026)](#ref-EMSC2026a)). The tab Earthquakes of Natural Hazards reads any of them in the same text format; the function `fdsn_events` asks for each year on its own, splits an interval of 4,500 events or more in two, and keeps each event once.

## The Gutenberg-Richter Relation

Gutenberg and Richter estimated the frequency of earthquakes in California by comparing it with that of the world as a whole ([Gutenberg and Richter (1944)](#ref-GR1944a)); the relation that bears their names gives the logarithm of the number of events of a magnitude or more as a − bM. The Next Step Frequency and Magnitude of the tab Earthquakes of Natural Hazards plots the number of events of each magnitude or more on a logarithmic scale beside the line of the b-value.

## The Magnitude of Completeness

Wiemer and Wyss found the minimum magnitude of complete reporting strongly heterogeneous in all the catalogues they studied, and recommend that studies depending on complete sets of small earthquakes keep to areas with similar Mc or raise the minimum magnitude ([Wiemer and Wyss (2000)](#ref-WW2000a)); Woessner and Wiemer found that earlier techniques underestimated it by 0.2 on average for the Landers aftershock sequence ([Woessner and Wiemer (2005)](#ref-WW2005a)). The function `completeness_magnitude` of SmartRegions.jl takes the magnitude of the bin of 0.1 with the most events, the maximum curvature, plus 0.2, and the tab Earthquakes of Natural Hazards estimates the b-value from the events of that magnitude or more.

## The b-Value

Marzocchi and Sandri review the estimation of the b-value and its uncertainty, and show that assuming a continuous magnitude for binned magnitudes can bias the b-value strongly and underestimate its uncertainty, which a simple correction to the continuous formula reduces drastically ([Marzocchi and Sandri (2003)](#ref-MS2003a)); Shi and Bolt give the standard error of the b-value for large samples ([Shi and Bolt (1982)](#ref-SB1982a)). The function `b_value` of SmartRegions.jl gives the maximum likelihood b-value corrected for bins of 0.1 with the standard error of Shi and Bolt, and the tab Earthquakes of Natural Hazards prints both with the a-value.

## The Modified Omori Law

The modified Omori formula n(t) = K(t + c)^−p gives the rate of aftershocks at time t after a main shock; its index p usually lies between 0.9 and 1.5 and differs from sequence to sequence, and c is strongly influenced by the incomplete detection of small aftershocks early in a sequence ([Utsu, Ogata and Matsu'ura (1995)](#ref-UOM1995a)). Ogata estimates its parameters by maximum likelihood from the times of the aftershocks, as a non-stationary Poisson process ([Ogata (1983)](#ref-Oga1983a)). The function `omori_fit` of SmartRegions.jl does so with the simplex of Nelder and Mead ([Nelder and Mead (1965)](#ref-NM1965a)), and the Next Step Aftershocks of the Largest Event of the tab Earthquakes of Natural Hazards fits it to the events of M 3 or more of the 30 days after the largest.

## The b-Value Through Time

Shi and Bolt found that stable estimates of the b-value needed a space-time window of about 100 earthquakes in their example from central California, and that some of its fluctuations were statistically significant and some were not ([Shi and Bolt (1982)](#ref-SB1982a)). The Next Step The b-Value Through Time of the tab Earthquakes of Natural Hazards gives the magnitude of completeness and the b-value with its standard error for windows of 2,000 events, each half over the one before.

## References

<a id="ref-EMSC2026a"></a>European-Mediterranean Seismological Centre (2026). Seismic Portal: FDSN Event Web Service. [www.seismicportal.eu/fdsn-wsevent.html](https://www.seismicportal.eu/fdsn-wsevent.html)

<a id="ref-GR1944a"></a>Gutenberg, B. and Richter, C. F. (1944). Frequency of Earthquakes in California. *Bulletin of the Seismological Society of America*, 34(4), 185–188. [doi:10.1785/bssa0340040185](https://doi.org/10.1785/bssa0340040185)

<a id="ref-IFDSN2026a"></a>International Federation of Digital Seismograph Networks (2026). FDSN Web Services. [www.fdsn.org/webservices](https://www.fdsn.org/webservices/)

<a id="ref-IWG2007a"></a>ISIDe Working Group (2007). Italian Seismological Instrumental and Parametric Database (ISIDe). [doi:10.13127/iside](https://doi.org/10.13127/iside)

<a id="ref-MS2003a"></a>Marzocchi, W. and Sandri, L. (2003). A Review and New Insights on the Estimation of the b-Value and Its Uncertainty. *Annals of Geophysics*, 46(6), 1271–1282. [doi:10.4401/ag-3472](https://doi.org/10.4401/ag-3472)

<a id="ref-NM1965a"></a>Nelder, J. A. and Mead, R. (1965). A Simplex Method for Function Minimization. *The Computer Journal*, 7(4), 308–313. [doi:10.1093/comjnl/7.4.308](https://doi.org/10.1093/comjnl/7.4.308)

<a id="ref-Oga1983a"></a>Ogata, Y. (1983). Estimation of the Parameters in the Modified Omori Formula for Aftershock Frequencies by the Maximum Likelihood Procedure. *Journal of Physics of the Earth*, 31(2), 115–124. [doi:10.4294/jpe1952.31.115](https://doi.org/10.4294/jpe1952.31.115)

<a id="ref-SB1982a"></a>Shi, Y. and Bolt, B. A. (1982). The Standard Error of the Magnitude-Frequency b Value. *Bulletin of the Seismological Society of America*, 72(5), 1677–1687. [doi:10.1785/bssa0720051677](https://doi.org/10.1785/bssa0720051677)

<a id="ref-USGS2017a"></a>U.S. Geological Survey (2017). Advanced National Seismic System (ANSS) Comprehensive Catalog. [doi:10.5066/f7ms3qzh](https://doi.org/10.5066/f7ms3qzh)

<a id="ref-UOM1995a"></a>Utsu, T., Ogata, Y. and Matsu'ura, R. S. (1995). The Centenary of the Omori Formula for a Decay Law of Aftershock Activity. *Journal of Physics of the Earth*, 43(1), 1–33. [doi:10.4294/jpe1952.43.1](https://doi.org/10.4294/jpe1952.43.1)

<a id="ref-WW2000a"></a>Wiemer, S. and Wyss, M. (2000). Minimum Magnitude of Completeness in Earthquake Catalogs: Examples from Alaska, the Western United States, and Japan. *Bulletin of the Seismological Society of America*, 90(4), 859–869. [doi:10.1785/0119990114](https://doi.org/10.1785/0119990114)

<a id="ref-WW2005a"></a>Woessner, J. and Wiemer, S. (2005). Assessing the Quality of Earthquake Catalogues: Estimating the Magnitude of Completeness and Its Uncertainty. *Bulletin of the Seismological Society of America*, 95(2), 684–698. [doi:10.1785/0120040007](https://doi.org/10.1785/0120040007)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Tropical Storms](tropical-storms.md) · [Landslides](landslides.md)
