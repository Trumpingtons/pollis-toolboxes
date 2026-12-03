# Access to Public Services and Citizen Engagement — Overview

## Public Services and Their Residents

A city's residents reach its services through many doors: they report problems, apply for permits, vote on how part of the budget is spent, and walk to the parks and bus stops near them. The panel Access to Public Services and Citizen Engagement measures each of these from open data: the requests made to New York City's 311 and how soon the agencies close them, the rounds of the crews that answer them, the days Chicago takes to issue a building permit, the projects Cambridge's residents chose in its participatory budgeting, and whether the poorer census tracts of a county lie farther from its parks or bus stops than the richer.

## Reporting Problems to 311

311 is a telephone and web service that allows the residents of many cities to report nonemergency problems with city services to their local government; Minkoff explained the variation in the volume of 311 contacts across the census tracts of New York City by the propensity of residents to make contact and by the condition of the place ([Minkoff (2016)](#ref-Min2016a)). Kontokosta and Hong studied how socio-spatial disparities in complaint behaviour affect the fairness of decisions based on 311 data ([Kontokosta and Hong (2021)](#ref-KH2021c)). The tab Service Requests of Access to Public Services and Citizen Engagement reads New York City's requests from NYC Open Data ([NYC 311 (2026)](#ref-NYC2026a)); the wiki Service Requests describes them.

## Sending Crews to the Tickets

Fisher and Jaikumar assigned the customers of a vehicle routing problem to vehicles first, and then routed each vehicle through its customers ([Fisher and Jaikumar (1981)](#ref-FJ1981a)). The tab Crew Rounds of Access to Public Services and Citizen Engagement splits the sites of a community board's tickets among crews by k-means ([Lloyd (1982)](#ref-Llo1982a)), from centres chosen by the farthest-first rule of Gonzalez ([Gonzalez (1985)](#ref-Gon1985a)), and orders each crew's sites by the nearest-neighbour rule and 2-opt ([Rosenkrantz, Stearns and Lewis (1977)](#ref-RSL1977a); [Croes (1958)](#ref-Cro1958a)); the wiki Crew Rounds describes how.

## Permits

The City of Chicago publishes the building permits it has issued since 2006, with their types, review types, dates of application and issue, processing times and fees ([City of Chicago (2026)](#ref-CC2026a)). The tab Permits of Access to Public Services and Citizen Engagement gives the days to issue each type of permit and its fees; the wiki Permits describes the data.

## Participatory Budgeting

Cabannes described participatory budgeting, in Brazil and elsewhere, as a significant area of innovation in democracy and local development ([Cabannes (2004)](#ref-Cab2004a)); Goel and colleagues examined the voting methods used in it and proposed knapsack voting ([Goel et al. (2019)](#ref-GKSA2019a)). The City of Cambridge, Massachusetts, publishes the projects on the final ballot of each cycle of its participatory budgeting since 2014–2015, with their votes, costs and whether they won ([City of Cambridge Budget Department (2026)](#ref-CCBD2026a)). The tab Participatory Budgeting of Access to Public Services and Citizen Engagement sets the winners beside the projects that two rules of allocation would fund; the wiki Participatory Budgeting describes them.

## Service Deserts and Spatial Equity

Talen and Anselin evaluated measures of accessibility to public playgrounds and the importance of method in assessing whether the distribution of urban public services is equitable ([Talen and Anselin (1998)](#ref-TA1998a)); Wolch, Byrne and Newell reviewed the uneven access to urban green space by income and ethnicity ([Wolch, Byrne and Newell (2014)](#ref-WBN2014a)). The tab Service Deserts of Access to Public Services and Citizen Engagement measures the distance from the census tracts of a county of the United States to the nearest park or bus stop by the income of the tract, with the concentration index of Wagstaff, Paci and van Doorslaer ([Wagstaff, Paci and van Doorslaer (1991)](#ref-WPV1991a)); the wiki Service Deserts describes how.

## The Data of Access to Public Services and Citizen Engagement

Every source of Access to Public Services and Citizen Engagement is open and needs no account. The requests to 311, Chicago's permits and Cambridge's ballots are read from the Socrata open data portals of the three cities through the Socrata Open Data API ([Tyler Technologies (2026)](#ref-TT2026a)); the census tracts come from the TIGERweb services of the United States Census Bureau ([United States Census Bureau (2026b)](#ref-USCB2026b)) and their income and population from the summary files of the American Community Survey ([United States Census Bureau (2026c)](#ref-USCB2026c)); and the streets, parks and bus stops come from OpenStreetMap through the Overpass API ([Haklay and Weber (2008)](#ref-HW2008a); [OpenStreetMap Wiki contributors (2026)](#ref-OSMWC2026b)). The panel reads them into DuckDB with DuckDB.jl and Tables.jl, and draws its charts with ECharts.jl ([Raasveldt and Mühleisen (2026)](#ref-RM2026a); [Quinn (2023)](#ref-Qui2023c); [Zwitch (2026)](#ref-Zwi2026a)).

## References

<a id="ref-Cab2004a"></a>Cabannes, Y. (2004). Participatory budgeting: a significant contribution to participatory democracy. *Environment and Urbanization*, 16(1), 27–46. [doi:10.1630/095624704323026133](https://doi.org/10.1630/095624704323026133)

<a id="ref-CCBD2026a"></a>City of Cambridge Budget Department (2026). Participatory Budgeting Final Ballot Projects. [data.cambridgema.gov/Budget-Finance/Participatory-Budgeting-Final-Ballot-Projects/uhwd-9y6q](https://data.cambridgema.gov/Budget-Finance/Participatory-Budgeting-Final-Ballot-Projects/uhwd-9y6q)

<a id="ref-CC2026a"></a>City of Chicago (2026). Building Permits. [data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu](https://data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu)

<a id="ref-Cro1958a"></a>Croes, G. A. (1958). A Method for Solving Traveling-Salesman Problems. *Operations Research*, 6(6), 791–812. [doi:10.1287/opre.6.6.791](https://doi.org/10.1287/opre.6.6.791)

<a id="ref-FJ1981a"></a>Fisher, M. L. and Jaikumar, R. (1981). A generalized assignment heuristic for vehicle routing. *Networks*, 11(2), 109–124. [doi:10.1002/net.3230110205](https://doi.org/10.1002/net.3230110205)

<a id="ref-GKSA2019a"></a>Goel, A., Krishnaswamy, A. K., Sakshuwong, S. and Aitamurto, T. (2019). Knapsack Voting for Participatory Budgeting. *ACM Transactions on Economics and Computation*, 7(2), 1–27. [doi:10.1145/3340230](https://doi.org/10.1145/3340230)

<a id="ref-Gon1985a"></a>Gonzalez, T. F. (1985). Clustering to minimize the maximum intercluster distance. *Theoretical Computer Science*, 38, 293–306. [doi:10.1016/0304-3975(85)90224-5](https://doi.org/10.1016/0304-3975(85)90224-5)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-KH2021c"></a>Kontokosta, C. E. and Hong, B. (2021). Bias in smart city governance: How socio-spatial disparities in 311 complaint behavior impact the fairness of data-driven decisions. *Sustainable Cities and Society*, 64, 102503. [doi:10.1016/j.scs.2020.102503](https://doi.org/10.1016/j.scs.2020.102503)

<a id="ref-Llo1982a"></a>Lloyd, S. (1982). Least squares quantization in PCM. *IEEE Transactions on Information Theory*, 28(2), 129–137. [doi:10.1109/TIT.1982.1056489](https://doi.org/10.1109/TIT.1982.1056489)

<a id="ref-Min2016a"></a>Minkoff, S. L. (2016). NYC 311: A Tract-Level Analysis of Citizen–Government Contacting in New York City. *Urban Affairs Review*, 52(2), 211–246. [doi:10.1177/1078087415577796](https://doi.org/10.1177/1078087415577796)

<a id="ref-NYC2026a"></a>NYC 311 (2026). 311 Service Requests from 2020 to Present. [data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9)

<a id="ref-OSMWC2026b"></a>OpenStreetMap Wiki contributors (2026). Overpass API/Overpass QL. [wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)

<a id="ref-Qui2023c"></a>Quinn, J. (2023). Tables.jl: An interface for tables in Julia. [github.com/JuliaData/Tables.jl](https://github.com/JuliaData/Tables.jl)

<a id="ref-RM2026a"></a>Raasveldt, M. and Mühleisen, H. (2026). DuckDB.jl: The DuckDB Julia package. [github.com/duckdb/DuckDB.jl](https://github.com/duckdb/DuckDB.jl)

<a id="ref-RSL1977a"></a>Rosenkrantz, D. J., Stearns, R. E. and Lewis, P. M., II (1977). An Analysis of Several Heuristics for the Traveling Salesman Problem. *SIAM Journal on Computing*, 6(3), 563–581. [doi:10.1137/0206041](https://doi.org/10.1137/0206041)

<a id="ref-TA1998a"></a>Talen, E. and Anselin, L. (1998). Assessing Spatial Equity: An Evaluation of Measures of Accessibility to Public Playgrounds. *Environment and Planning A: Economy and Space*, 30(4), 595–613. [doi:10.1068/a300595](https://doi.org/10.1068/a300595)

<a id="ref-TT2026a"></a>Tyler Technologies (2026). Socrata Open Data API (SODA): Queries using SODA. [dev.socrata.com/docs/queries](https://dev.socrata.com/docs/queries/)

<a id="ref-USCB2026b"></a>United States Census Bureau (2026b). TIGERweb REST Services. [tigerweb.geo.census.gov/tigerwebmain/TIGERweb_restmapservice.html](https://tigerweb.geo.census.gov/tigerwebmain/TIGERweb_restmapservice.html)

<a id="ref-USCB2026c"></a>United States Census Bureau (2026c). American Community Survey 5-Year Table-Based Summary File. [www.census.gov/programs-surveys/acs/data/summary-file.html](https://www.census.gov/programs-surveys/acs/data/summary-file.html)

<a id="ref-WPV1991a"></a>Wagstaff, A., Paci, P. and van Doorslaer, E. (1991). On the measurement of inequalities in health. *Social Science & Medicine*, 33(5), 545–557. [doi:10.1016/0277-9536(91)90212-U](https://doi.org/10.1016/0277-9536(91)90212-U)

<a id="ref-WBN2014a"></a>Wolch, J. R., Byrne, J. and Newell, J. P. (2014). Urban green space, public health, and environmental justice: The challenge of making cities ‘just green enough’. *Landscape and Urban Planning*, 125, 234–244. [doi:10.1016/j.landurbplan.2014.01.017](https://doi.org/10.1016/j.landurbplan.2014.01.017)

<a id="ref-Zwi2026a"></a>Zwitch, R. (2026). ECharts.jl: Julia Package for the Apache ECharts v6 Visualization Library. [github.com/randyzwitch/ECharts.jl](https://github.com/randyzwitch/ECharts.jl)

## See Also
- [Factsheet](factsheet.md) · [Service Requests](service-requests.md) · [Crew Rounds](crew-rounds.md) · [Permits](permits.md) · [Participatory Budgeting](participatory-budgeting.md) · [Service Deserts](service-deserts.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
