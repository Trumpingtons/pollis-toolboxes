# Crew Rounds

## Cluster First, Route Second

Fisher and Jaikumar considered a vehicle routing problem in which a fleet serves the orders of customers, and presented a heuristic that first assigns the customers to the vehicles and then determines the route each vehicle follows through its customers ([Fisher and Jaikumar (1981)](#ref-FJ1981a)). The tab Crew Rounds of Access to Public Services and Citizen Engagement follows the same two steps for the tickets of 311 in a community board: it splits their sites among the Crews, and then orders each crew's sites into a round.

## Sites of the Tickets

The tab Crew Rounds of Access to Public Services and Citizen Engagement reads the requests of the Request made in the Community Board over the Days to the Day, from NYC Open Data ([NYC 311 (2026)](#ref-NYC2026a)), and groups the tickets at the same place, to five decimals of a degree, into a site, so that several reports of one problem are served by one visit. Tickets without a place cannot be visited and are left out; Snapping Check counts them.

## Splitting the Sites Among Crews

Lloyd's algorithm of least squares quantization alternates two steps: each point goes to its nearest centre, and each centre moves to the mean of its points ([Lloyd (1982)](#ref-Llo1982a)). Gonzalez chose the heads of clusters one by one, each the point farthest from those already chosen ([Gonzalez (1985)](#ref-Gon1985a)). The function `crew_split` of SmartRegions.jl starts from the site farthest from the mean of the sites, adds centres by Gonzalez's rule, and then runs Lloyd's two steps until no site changes crew, on a plane tangent at the mean latitude. The split depends only on where the sites are, not on the streets between them or on how many tickets each holds.

## A Round for Each Crew

Rosenkrantz, Stearns and Lewis analysed the nearest-neighbour rule for the travelling salesman problem ([Rosenkrantz, Stearns and Lewis (1977)](#ref-RSL1977a)), and Croes improved a tour by reversing stretches of it ([Croes (1958)](#ref-Cro1958a)). The tab Crew Rounds of Access to Public Services and Citizen Engagement times the fastest paths between the sites on OpenStreetMap's streets open to motor vehicles, at their speed limits, and orders each crew's sites with the function `collection_tour` of SmartRegions.jl: from the site of its oldest ticket, the nearest site not yet visited, then reversals of stretches while they shorten the round. The round does not return to its start, since the data give no depot.

## How Many Crews

The tab Crew Rounds of Access to Public Services and Citizen Engagement gives the minutes of driving of each crew's round, of all the rounds together, and of a single crew serving every site. The Next Step Crews Compared repeats the split and the rounds with one to five crews: more crews shorten the longest round, and the total driving changes less. The minutes are of driving between the sites only, not of the work at each site.

## References

<a id="ref-Cro1958a"></a>Croes, G. A. (1958). A Method for Solving Traveling-Salesman Problems. *Operations Research*, 6(6), 791–812. [doi:10.1287/opre.6.6.791](https://doi.org/10.1287/opre.6.6.791)

<a id="ref-FJ1981a"></a>Fisher, M. L. and Jaikumar, R. (1981). A generalized assignment heuristic for vehicle routing. *Networks*, 11(2), 109–124. [doi:10.1002/net.3230110205](https://doi.org/10.1002/net.3230110205)

<a id="ref-Gon1985a"></a>Gonzalez, T. F. (1985). Clustering to minimize the maximum intercluster distance. *Theoretical Computer Science*, 38, 293–306. [doi:10.1016/0304-3975(85)90224-5](https://doi.org/10.1016/0304-3975(85)90224-5)

<a id="ref-Llo1982a"></a>Lloyd, S. (1982). Least squares quantization in PCM. *IEEE Transactions on Information Theory*, 28(2), 129–137. [doi:10.1109/TIT.1982.1056489](https://doi.org/10.1109/TIT.1982.1056489)

<a id="ref-NYC2026a"></a>NYC 311 (2026). 311 Service Requests from 2020 to Present. [data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9)

<a id="ref-RSL1977a"></a>Rosenkrantz, D. J., Stearns, R. E. and Lewis, P. M., II (1977). An Analysis of Several Heuristics for the Traveling Salesman Problem. *SIAM Journal on Computing*, 6(3), 563–581. [doi:10.1137/0206041](https://doi.org/10.1137/0206041)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Service Requests](service-requests.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
