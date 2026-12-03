# Access to Public Services and Citizen Engagement — Diagnostics

## Requests Without a Place

Each request of NYC Open Data's 311 dataset has a place when it was reported at one ([NYC 311 (2026)](#ref-NYC2026a)), and some kinds of request often have none. The Next Step Requests Check of Service Requests counts the requests without a place; the tab Crew Rounds of Access to Public Services and Citizen Engagement leaves them out, since no crew can be sent to them, and Snapping Check counts them for the tickets of a board.

## Requests Still Open or Closed Before They Opened

NYC Open Data's 311 dataset is updated daily, and the values of many of its fields change over time ([NYC 311 (2026)](#ref-NYC2026a)). A request still open has no closing date and is left out of the hours to close it in the tab Service Requests of Access to Public Services and Citizen Engagement; a request closed before it was created is left out too. Requests Check counts both, and the requests in no borough.

## Duplicate Requests

Several residents can report the same problem. The Next Step Resolutions of Service Requests gives the resolutions the agencies wrote, among them requests found to be duplicates of an earlier one; the tab Crew Rounds of Access to Public Services and Citizen Engagement groups the tickets at the same place into one site.

## Channels Not Recorded

NYC Open Data's 311 dataset gives the channel of each request, by phone, online, by the mobile application, or other or unknown ([NYC 311 (2026)](#ref-NYC2026a)). For some agencies most requests have an unknown channel; the Next Step Channels of Service Requests gives the share of each channel for each agency, the unknown among them.

## Sites Far From the Streets

The tab Crew Rounds of Access to Public Services and Citizen Engagement starts each path at the node of OpenStreetMap's street network nearest to a site. The Next Step Snapping Check gives the sites farthest from their nodes: a site tens of metres from the network may lie in a park or a yard, and its minutes count from the node.

## Overpass Busy

The tabs Crew Rounds and Service Deserts of Access to Public Services and Citizen Engagement read OpenStreetMap through the Overpass API ([OpenStreetMap Wiki contributors (2026)](#ref-OSMWC2026b)). When the server is busy, SmartRegions.jl tries again after a pause and reports it; the files read are kept in the folder civic, so a second run does not ask the server again.

## Dates of Permits

The Chicago Data Portal gives for each permit its processing time and its dates of application and issue ([City of Chicago (2026)](#ref-CC2026a)). The Next Step Permits Check of Permits counts the permits without a processing time, those whose processing time differs from the days between the two dates, those applied for after they were issued, and those without a fee or a place.

## The Budget of a Cycle

Cambridge's data on its participatory budgeting give the votes and costs of the projects on each ballot and which won, but not the budget of the cycle ([City of Cambridge Budget Department (2026)](#ref-CCBD2026a)). The Next Steps Ballot Check, Rules Compared and Cycles Compared of Participatory Budgeting take as the budget the cost of the projects that won.

## Income Estimates Not Available

The table-based summary files of the American Community Survey give an estimate for every geography ([United States Census Bureau (2026c)](#ref-USCB2026c)), and write an estimate that is not available as a negative code. The tab Service Deserts of Access to Public Services and Citizen Engagement treats a negative median household income as missing, and leaves out of the quintiles the tracts without an income estimate or without people; the Next Step Tracts Check counts them.

## Bus Stops and Parks Mapped in OpenStreetMap

OpenStreetMap is edited by its contributors ([Haklay and Weber (2008)](#ref-HW2008a)), and how completely it maps a city's bus stops or parks varies from place to place. The Next Step Tracts Check of Service Deserts gives the features of the service read, by kind of geometry; a count far below the stops of the transit agency of the county means that the distances of the tab Service Deserts of Access to Public Services and Citizen Engagement are too long.

## Distances as the Crow Flies

The tab Service Deserts of Access to Public Services and Citizen Engagement measures the straight distance from the internal point of each tract to the nearest service, not the walk along the streets, and not from every home of the tract. A large tract has homes much nearer or farther than its internal point; Talen and Anselin showed that the method of measuring accessibility affects the conclusions drawn about equity ([Talen and Anselin (1998)](#ref-TA1998a)).

## References

<a id="ref-CCBD2026a"></a>City of Cambridge Budget Department (2026). Participatory Budgeting Final Ballot Projects. [data.cambridgema.gov/Budget-Finance/Participatory-Budgeting-Final-Ballot-Projects/uhwd-9y6q](https://data.cambridgema.gov/Budget-Finance/Participatory-Budgeting-Final-Ballot-Projects/uhwd-9y6q)

<a id="ref-CC2026a"></a>City of Chicago (2026). Building Permits. [data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu](https://data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu)

<a id="ref-HW2008a"></a>Haklay, M. and Weber, P. (2008). OpenStreetMap: User-Generated Street Maps. *IEEE Pervasive Computing*, 7(4), 12–18. [doi:10.1109/MPRV.2008.80](https://doi.org/10.1109/MPRV.2008.80)

<a id="ref-NYC2026a"></a>NYC 311 (2026). 311 Service Requests from 2020 to Present. [data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9)

<a id="ref-OSMWC2026b"></a>OpenStreetMap Wiki contributors (2026). Overpass API/Overpass QL. [wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)

<a id="ref-TA1998a"></a>Talen, E. and Anselin, L. (1998). Assessing Spatial Equity: An Evaluation of Measures of Accessibility to Public Playgrounds. *Environment and Planning A: Economy and Space*, 30(4), 595–613. [doi:10.1068/a300595](https://doi.org/10.1068/a300595)

<a id="ref-USCB2026c"></a>United States Census Bureau (2026c). American Community Survey 5-Year Table-Based Summary File. [www.census.gov/programs-surveys/acs/data/summary-file.html](https://www.census.gov/programs-surveys/acs/data/summary-file.html)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Service Requests](service-requests.md) · [Crew Rounds](crew-rounds.md) · [Permits](permits.md) · [Participatory Budgeting](participatory-budgeting.md) · [Service Deserts](service-deserts.md) · [Decision Guide](decision-guide.md)
