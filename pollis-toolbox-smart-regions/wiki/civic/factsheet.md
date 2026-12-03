# Access to Public Services and Citizen Engagement — Factsheet

**Access to Public Services and Citizen Engagement** computes, from open data that needs no account, five views of how a city serves its residents and how they take part: the service requests made to New York City's 311 and the agencies they are routed to ([NYC 311 (2026)](#ref-NYC2026a)); the tickets of a community board split among crews, with a round for each ([Fisher and Jaikumar (1981)](#ref-FJ1981a)); the building permits of Chicago and the days to issue them ([City of Chicago (2026)](#ref-CC2026a)); the participatory budgeting of Cambridge, Massachusetts ([City of Cambridge Budget Department (2026)](#ref-CCBD2026a)); and the distance from the census tracts of a county of the United States to the nearest park or bus stop, by income ([Talen and Anselin (1998)](#ref-TA1998a)).

| Item | Access to Public Services and Citizen Engagement panel |
|---|---|
| **Purpose** | How many requests of a kind 311 receives and how soon they are closed, how to split a board's tickets among crews, how long permits take, which projects a participatory budget funds, and whether the poorer tracts of a county are farther from parks or bus stops |
| **Input** | A Request and two days; a Request, a Community Board, a Day, the Days and the Crews; two days of issue of permits; a Cycle; a County, its State, a Service and a Walk Distance |
| **Core packages** | [SmartRegions.jl](https://github.com/Trumpingtons/SmartRegions.jl) (`nyc_requests`, `socrata`, `crew_split`, `osm_streets`, `street_network`, `nearest_node`, `travel_matrix`, `collection_tour`, `chicago_permits`, `cambridge_budgeting`, `budget_allocation`, `us_tracts`, `acs_table`, `osm_overpass`, `osm_read`, `utmzone`, `concentration_index`), [DuckDB.jl](https://github.com/duckdb/DuckDB.jl), [Tables.jl](https://github.com/JuliaData/Tables.jl) |
| **Tabs** | Service Requests; Crew Rounds; Permits; Participatory Budgeting; Service Deserts |
| **Account** | None |
| **Examples** | Potholes reported to 311 in October 2026; street lights out in community board 10 of Brooklyn in the first week of October 2026; Chicago's permits of 2025; cycle 12 of Cambridge's participatory budgeting; the parks of Philadelphia County |

## What Each Tab of Access to Public Services and Citizen Engagement Computes

| Tab | Data | Computation | Table |
|---|---|---|---|
| Service Requests | New York City's 311 service requests of a kind between two days, from NYC Open Data | The requests of each borough, the agencies they were routed to, the share closed, and the median and 90th percentile of the hours to close them | `requests`, `handled` |
| Crew Rounds | The same requests in a community board over a few days, and OpenStreetMap's streets | The sites of the tickets split among crews by k-means, and a round for each crew by the nearest-neighbour rule and 2-opt | `tickets` |
| Permits | The building permits Chicago issued between two days, from the Chicago Data Portal | The permits of each type, the median and 90th percentile of the days to issue them, the share issued the day of application, and the median fee | `permits` |
| Participatory Budgeting | The projects on every final ballot of Cambridge's participatory budgeting | The votes, cost and votes per $1,000 of each project of a cycle, the winners, and the projects the greedy and utilitarian rules fund | `projects` |
| Service Deserts | The census tracts of a county from TIGERweb, their median household income and population from the American Community Survey, and the parks or bus stops of OpenStreetMap | The distance from each tract to the nearest service, the share of the people of each income quintile in tracts beyond the Walk Distance, and the concentration index of the distance by income | `tracts`, `income`, `population`, `services`, `access`, `ranked` |

## Files Kept in the Folder of Access to Public Services and Citizen Engagement

The panel keeps its downloads in the folder civic of the Folder. The summary files of the American Community Survey are downloaded once for each table; the streets of OpenStreetMap around the tickets of Crew Rounds, and the parks or bus stops of a county, are kept as files for each place. The requests to 311, the permits, the ballots and the census tracts are read when the tab runs, and not kept. The Export Next Steps write their CSV files in the same folder.

## What the Next Steps of Access to Public Services and Citizen Engagement Do

| Group | Action | What it shows |
|---|---|---|
| Visualise | Requests by Day, Rounds Drawn, Days to Issue by Month, Votes and Costs, Desert Map | The requests opened and closed each day; each crew's round on a plane of longitude and latitude; the median days to issue the three most frequent types of permit, month by month; the votes and cost of each project; each tract coloured by its distance to the service |
| Diagnose | Requests Check, Snapping Check, Permits Check, Ballot Check, Tracts Check | Requests without a place or a closing date; the sites farthest from the streets; permits whose dates and processing time disagree; whether the winners are those of the greedy rule; tracts without an income estimate or people, and the features of the service read |
| Compare | Community Boards, Channels, Crews Compared, Community Areas, Review Types, Rules Compared, Cycles Compared, Deserts by Distance | The boards with the most and fewest requests; the channels of every request of a week by agency; one to five crews; the community areas of Chicago; the review types of permits; the greedy and utilitarian rules; every cycle; the deserts at 400, 800 and 1,200 m |
| Interpret | Resolutions, Hours to Close by Weekday, Fees and Costs, Winners and Costs, Lowest-Income Deserts, Concentration Curve | The agencies' resolutions; the hours to close by day of creation; the fee for every $1,000 of the cost of the work; the cost and votes of the winners and the others; the poorest tracts beyond the Walk Distance; the share of the distance borne by the poorer people |
| Export | Save Requests as CSV, Save Rounds as CSV, Save Permits as CSV, Save Projects as CSV, Save Tracts as CSV | The tables of the tab, as files |

## References

<a id="ref-CCBD2026a"></a>City of Cambridge Budget Department (2026). Participatory Budgeting Final Ballot Projects. [data.cambridgema.gov/Budget-Finance/Participatory-Budgeting-Final-Ballot-Projects/uhwd-9y6q](https://data.cambridgema.gov/Budget-Finance/Participatory-Budgeting-Final-Ballot-Projects/uhwd-9y6q)

<a id="ref-CC2026a"></a>City of Chicago (2026). Building Permits. [data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu](https://data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu)

<a id="ref-FJ1981a"></a>Fisher, M. L. and Jaikumar, R. (1981). A generalized assignment heuristic for vehicle routing. *Networks*, 11(2), 109–124. [doi:10.1002/net.3230110205](https://doi.org/10.1002/net.3230110205)

<a id="ref-NYC2026a"></a>NYC 311 (2026). 311 Service Requests from 2020 to Present. [data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9)

<a id="ref-TA1998a"></a>Talen, E. and Anselin, L. (1998). Assessing Spatial Equity: An Evaluation of Measures of Accessibility to Public Playgrounds. *Environment and Planning A: Economy and Space*, 30(4), 595–613. [doi:10.1068/a300595](https://doi.org/10.1068/a300595)

## See Also
- [Overview](overview.md) · [Service Requests](service-requests.md) · [Crew Rounds](crew-rounds.md) · [Permits](permits.md) · [Participatory Budgeting](participatory-budgeting.md) · [Service Deserts](service-deserts.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
