# Microgrid

## The Microgrid as a Subsystem of Generation and Loads

Lasseter and Paigi argued that individual distributed generators can cause as many problems as they solve, and that a better way to realise the potential of distributed generation is a system approach that views generation and the associated loads as a subsystem, a microgrid; during disturbances, the generation and its loads can separate from the distribution system and isolate the microgrid's load from the disturbance, without harming the integrity of the transmission grid ([Lasseter and Paigi (2004)](#ref-LP2004a)). A building with solar panels on its roof and a battery beside it is among the smallest such subsystems.

## The Output of a Photovoltaic System from PVGIS

PVGIS, the Photovoltaic Geographical Information System of the European Commission's Joint Research Centre, answers requests over the web without an account, among them the hourly radiation and the hourly output of a photovoltaic system of a given peak power, losses, slope and azimuth at a point, for the years of its radiation databases ([European Commission, Joint Research Centre (2026)](#ref-ECJRC2026a)). Huld, Müller and Gambardella described a solar radiation database for estimating the performance of photovoltaic systems in Europe and Africa, from which PVGIS draws ([Huld, Müller and Gambardella (2012)](#ref-HMG2012a)). The function `pvgis_hourly` of SmartRegions.jl asks PVGIS for the output of a system of Peak Power kWp with Slope and Azimuth in degrees (azimuth 0 facing south, 90 west, −90 east) and 14% of system losses, at the position of the building's site, and keeps the answer: the table `pv`, the output in kW of each hour.

## Times of PVGIS and of the Meters

PVGIS gives its hours in UTC, and the Building Data Genome 2 its readings in the local time of each site ([Miller et al. (2020)](#ref-MKPAP...2020a)). Microgrid turns each hour of PVGIS into the local time of the site, from its time zone in the metadata of BDG2, before it joins the output to the load, so that the solar output of midday meets the load of midday. Solar Output Check gives the yield of the system over the year and the month in kWh a kWp, its largest output and its hours producing, which show whether the output and its position are plausible.

## The Rule of Self-Consumption

Luthander, Widén, Nilsson and Palm reviewed the self-consumption of photovoltaic output in buildings, and the battery storage and load management that raise it ([Luthander et al. (2015)](#ref-LWNP2015a)). The function `battery_selfuse` runs a battery by the simplest rule: each hour, the solar output beyond the load charges the battery, as far as its power and the room left in it allow, and the load beyond the solar output is met from the battery, as far as its power and its charge allow; the rest is drawn from the grid or sent to it. Its efficiency is 95% on the way in and on the way out, and it starts half full. The rule knows nothing of the hours to come.

## Peak Shaving by Linear Programming

Oudalov, Cherkaoui and Beguin sized a battery energy storage system to reduce the peak of a customer's load, maximising the economic benefit of a lower power demand payment with a battery of the least capacity, and ran it by dynamic programming ([Oudalov, Cherkaoui and Beguin (2007)](#ref-OCB2007a)). The function `battery_peakshave` makes the largest hourly power drawn from the grid in the period as small as it can be, by a linear programme over all its hours at once, with the energy drawn from the grid as a second and much smaller aim: the battery charges from the solar output or the grid and discharges into the load, within its power and capacity, with the same efficiency, starting half full and ending at least as full. It is written with JuMP and solved with HiGHS ([Lubin et al. (2023)](#ref-LDGHL...2023a); [Huangfu and Hall (2018)](#ref-HH2018a)). It knows the load and the output of every hour of the month in advance, so its peak is the lowest any schedule of that battery could reach, a bound for a battery run on forecasts.

## Self-Consumption, Self-Sufficiency and the Peak

Self-consumption is the share of the solar output used on site, and self-sufficiency the share of the load covered by the solar output ([Luthander et al. (2015)](#ref-LWNP2015a)). Microgrid gives, without a battery and with each schedule, the peak drawn from the grid, the energy drawn and the energy sent to it; Self-Consumption and Self-Sufficiency gives both shares. A schedule that shaves the peak may draw from the grid to charge the battery at hours of low load, and need not raise the self-consumption; a battery run by self-consumption may be empty at the hour of the peak. Battery Sizes and Each Month of the Year give the peak shaved by smaller and larger batteries and in each month.

## References

<a id="ref-ECJRC2026a"></a>European Commission, Joint Research Centre (2026). PVGIS: Photovoltaic Geographical Information System, API Non-Interactive Service. [joint-research-centre.ec.europa.eu](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en)

<a id="ref-HH2018a"></a>Huangfu, Q. and Hall, J. A. J. (2018). Parallelizing the Dual Revised Simplex Method. *Mathematical Programming Computation*, 10(1), 119–142. [doi:10.1007/s12532-017-0130-5](https://doi.org/10.1007/s12532-017-0130-5)

<a id="ref-HMG2012a"></a>Huld, T., Müller, R. and Gambardella, A. (2012). A new solar radiation database for estimating PV performance in Europe and Africa. *Solar Energy*, 86(6), 1803–1815. [doi:10.1016/j.solener.2012.03.006](https://doi.org/10.1016/j.solener.2012.03.006)

<a id="ref-LP2004a"></a>Lasseter, R. H. and Paigi, P. (2004). Microgrid: a conceptual solution. *2004 IEEE 35th Annual Power Electronics Specialists Conference*, 4285–4290. [doi:10.1109/PESC.2004.1354758](https://doi.org/10.1109/PESC.2004.1354758)

<a id="ref-LDGHL...2023a"></a>Lubin, M., Dowson, O., Dias Garcia, J., Huchette, J., Legat, B. and Vielma, J. P. (2023). JuMP 1.0: recent improvements to a modeling language for mathematical optimization. *Mathematical Programming Computation*, 15(3), 581–589. [doi:10.1007/s12532-023-00239-3](https://doi.org/10.1007/s12532-023-00239-3)

<a id="ref-LWNP2015a"></a>Luthander, R., Widén, J., Nilsson, D. and Palm, J. (2015). Photovoltaic self-consumption in buildings: A review. *Applied Energy*, 142, 80–94. [doi:10.1016/j.apenergy.2014.12.028](https://doi.org/10.1016/j.apenergy.2014.12.028)

<a id="ref-MKPAP...2020a"></a>Miller, C., Kathirgamanathan, A., Picchetti, B., Arjunan, P., Park, J. Y., Nagy, Z., Raftery, P., Hobson, B. W., Shi, Z. and Meggers, F. (2020). The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition. *Scientific Data*, 7, 368. [doi:10.1038/s41597-020-00712-x](https://doi.org/10.1038/s41597-020-00712-x)

<a id="ref-OCB2007a"></a>Oudalov, A., Cherkaoui, R. and Beguin, A. (2007). Sizing and Optimal Operation of Battery Energy Storage System for Peak Shaving Application. *2007 IEEE Lausanne Power Tech*, 621–625. [doi:10.1109/PCT.2007.4538388](https://doi.org/10.1109/PCT.2007.4538388)

## See Also
- [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Overview](overview.md) · [Factsheet](factsheet.md)
