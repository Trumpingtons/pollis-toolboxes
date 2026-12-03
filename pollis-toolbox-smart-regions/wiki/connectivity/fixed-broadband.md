# Fixed Broadband

## ARCEP's Statistics of Ma Connexion Internet

Arcep, France's regulator of electronic communications, publishes as open data the statistics of Ma connexion internet: for each commune, department and region of France, quarter by quarter since the third quarter of 2020, the number of premises, the share of them eligible to each technology of fixed internet access, and the share eligible to each download rate, under the Licence Ouverte ([Arcep (2026a)](#ref-Arc2026a)). The function `arcep_broadband` of SmartRegions.jl reads every quarter of the communes into one table, and the tab Fixed Broadband of the panel Rural Accessibility and Connectivity gives a commune's premises by rate and by technology against its department and France.

## Premises Eligible, Not Premises Connected

The statistics of Ma connexion internet count the premises, housing and business premises, that are eligible to an offer of each technology and rate, that is, where an operator can provide it ([Arcep (2026a)](#ref-Arc2026a)). They do not count the premises that subscribe, nor the rate a line delivers in practice. The tab Fixed Broadband of Rural Accessibility and Connectivity gives the share of the commune's premises eligible to each, and the tab Measured Speeds gives the rates that the users of Speedtest measure.

## The Technologies of Fixed Access

The statistics distinguish optical fibre to the premises, cable, copper lines (DSL), very-high-speed radio (THD radio), fixed 4G, high-speed radio (HD radio) and satellite ([Arcep (2026a)](#ref-Arc2026a)). The function `arcep_broadband` of SmartRegions.jl gives the premises eligible to each, the columns `fibre`, `cable`, `dsl`, `thd_radio`, `fixed_4g`, `hd_radio` and `satellite`; a premises eligible to several technologies counts in each. The tab Fixed Broadband of Rural Accessibility and Connectivity gives the share of each in the last quarter, and the share eligible to fibre and to DSL in each quarter since 2020; the Next Step DSL Quarter by Quarter lists the communes of the department none of whose premises count as eligible to DSL.

## Download Rates by Wired, Terrestrial or All Technologies

The statistics give the premises eligible to a download rate above 0.512, 3, 8, 30, 100 and 1,000 Mbit/s with all technologies, with terrestrial technologies and with wired ones ([Arcep (2026a)](#ref-Arc2026a)). Each rate counts the premises eligible to it or more, so the shares fall from the slowest rate to the fastest. The Rates By input of the tab Fixed Broadband in Rural Accessibility and Connectivity chooses which: Wired Lines (fibre, cable and DSL), Terrestrial (these, the two radios and fixed 4G), or All, With Satellite, which reaches almost every premises and so brings the shares of most rates close to 100%. The premises not eligible to 0.512 Mbit/s by those technologies, or without information, are counted apart, in `unknown`, and the Next Step Premises and Unknowns gives them each quarter.

## Fibre Quarter by Quarter

The function `arcep_broadband` of SmartRegions.jl gives each quarter's premises of every commune, so a commune, its department and France can be followed through the same quarters. The tab Fixed Broadband of Rural Accessibility and Connectivity gives the share of premises eligible to fibre, to 30 Mbit/s and to DSL in the commune, and to fibre in the department and in France, quarter by quarter; the Next Step Fibre Quarter by Quarter draws them, and Communes of the Department ranks the commune among the communes of its department by the share eligible to fibre ([Arcep (2026a)](#ref-Arc2026a)).

## References

<a id="ref-Arc2026a"></a>Arcep (2026a). Ma connexion internet : données ouvertes. [data.arcep.fr/fixe/maconnexioninternet](https://data.arcep.fr/fixe/maconnexioninternet/)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Mobile Sites](mobile-sites.md) · [Measured Speeds](measured-speeds.md)
