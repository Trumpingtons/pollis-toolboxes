# Service Requests

## 311 and Citizen–Government Contacting

311 is a telephone and web service that allows the residents of many cities to report nonemergency concerns and problems with city services to their local government ([Minkoff (2016)](#ref-Min2016a)). Minkoff explored the variation of the volume of 311 contacts across the census tracts of New York City, and explained it by the propensity of the people who live and work in a place to make contact and by the condition of the place ([Minkoff (2016)](#ref-Min2016a)). The tab Service Requests of Access to Public Services and Citizen Engagement reads the requests of a kind made in New York City between two days.

## New York City's Service Requests

NYC Open Data publishes, updated daily, the service requests made to New York City's 311 that can be directed to specific agencies: for each its complaint type, descriptor, the agency it was routed to, its dates of creation and closing, its status and resolution, its place, community board and borough, and the channel through which it was made ([NYC 311 (2026)](#ref-NYC2026a)). The function `nyc_requests` of SmartRegions.jl reads the requests of a period that meet a condition through the Socrata Open Data API, whose SoQL clauses select, filter and page the rows ([Tyler Technologies (2026)](#ref-TT2026a)). The tab Service Requests of Access to Public Services and Citizen Engagement selects them by their descriptor, the Request.

## The Agency a Request Is Routed To

Each request of NYC Open Data's 311 dataset names the agency it was directed to ([NYC 311 (2026)](#ref-NYC2026a)): the Department of Transportation for potholes and street lights, the Department of Sanitation for litter baskets. The tab Service Requests of Access to Public Services and Citizen Engagement counts the requests of each agency, and the Next Step Resolutions gives the resolutions the agency wrote most often, among them inspections that did not find the problem and requests closed as duplicates of an earlier one.

## Hours to Close a Request

The tab Service Requests of Access to Public Services and Citizen Engagement measures, for each request with a closing date, the hours from its creation to its closing, and gives for each borough the median and the 90th percentile of those hours and the share of the requests closed. A request still open when the data were read has no closing date and is left out of the hours, so a period that ends shortly before the data were read gives fewer long requests. The Next Step Hours to Close by Weekday gives the median by the day of the week a request was created.

## Channels of 311

NYC Open Data's 311 dataset gives the channel through which each request was made: by phone, online, by the mobile application, or other or unknown ([NYC 311 (2026)](#ref-NYC2026a)). The Next Step Channels of Service Requests asks NYC Open Data to count all the requests of the last seven days of the period, of every kind, by agency and channel, so that the share made online or by the mobile application can be read for each agency.

## Requests and the Places That Make Them

Kontokosta and Hong studied the socio-spatial disparities in 311 complaint behaviour in New York City and how they affect the fairness of decisions that city agencies base on complaint data ([Kontokosta and Hong (2021)](#ref-KH2021c)). The counts of requests by borough and by community board in the tab Service Requests of Access to Public Services and Citizen Engagement measure how often residents reported a problem, which depends on their propensity to report as well as on the problem itself ([Minkoff (2016)](#ref-Min2016a)).

## References

<a id="ref-KH2021c"></a>Kontokosta, C. E. and Hong, B. (2021). Bias in smart city governance: How socio-spatial disparities in 311 complaint behavior impact the fairness of data-driven decisions. *Sustainable Cities and Society*, 64, 102503. [doi:10.1016/j.scs.2020.102503](https://doi.org/10.1016/j.scs.2020.102503)

<a id="ref-Min2016a"></a>Minkoff, S. L. (2016). NYC 311: A Tract-Level Analysis of Citizen–Government Contacting in New York City. *Urban Affairs Review*, 52(2), 211–246. [doi:10.1177/1078087415577796](https://doi.org/10.1177/1078087415577796)

<a id="ref-NYC2026a"></a>NYC 311 (2026). 311 Service Requests from 2020 to Present. [data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9)

<a id="ref-TT2026a"></a>Tyler Technologies (2026). Socrata Open Data API (SODA): Queries using SODA. [dev.socrata.com/docs/queries](https://dev.socrata.com/docs/queries/)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Crew Rounds](crew-rounds.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
