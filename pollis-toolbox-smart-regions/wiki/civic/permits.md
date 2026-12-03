# Permits

## Chicago's Building Permits

The City of Chicago publishes the building permits it has issued from 2006 to the present, excluding those voided or revoked after issuance, with each permit's type, review type, work, dates of application and issue, processing time, fees, reported cost and place ([City of Chicago (2026)](#ref-CC2026a)). The function `chicago_permits` of SmartRegions.jl reads the permits issued between two days through the Socrata Open Data API ([Tyler Technologies (2026)](#ref-TT2026a)), without the names of their contacts. The tab Permits of Access to Public Services and Citizen Engagement gives, for each type, the permits issued, the median and 90th percentile of their days to issue, the share issued on the day of application and the median fee.

## Processing Time

The Chicago Data Portal gives for each permit its processing time, in days, beside its dates of application and issue ([City of Chicago (2026)](#ref-CC2026a)). The tab Permits of Access to Public Services and Citizen Engagement reports the processing time as the portal gives it, and the Next Step Permits Check counts the permits whose processing time differs from the days between their two dates, those applied for after they were issued and those without a processing time.

## Types and Review Types

Each of Chicago's permits has a permit type, such as express permit program, renovation or alteration, new construction or signs, and a review type, the review it went through, such as standard plan review or self certification ([City of Chicago (2026)](#ref-CC2026a)). The tab Permits of Access to Public Services and Citizen Engagement gives the days to issue by type; the Next Step Review Types gives them by review type, and Days to Issue by Month draws the median days of the three most frequent types month by month.

## Fees

Most types of Chicago's permits are issued subject to payment of the applicable fee ([City of Chicago (2026)](#ref-CC2026a)). The tab Permits of Access to Public Services and Citizen Engagement gives the median total fee of each type, and the Next Step Fees and Costs the median fee for every $1,000 of the reported cost of the work, over the permits with a reported cost.

## Community Areas

The permits of the Chicago Data Portal carry the community area in which they lie ([City of Chicago (2026)](#ref-CC2026a)). The Next Step Community Areas of Permits gives the community areas with at least 20 permits of the most frequent type, the slowest and the fastest by the median days to issue.

## References

<a id="ref-CC2026a"></a>City of Chicago (2026). Building Permits. [data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu](https://data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu)

<a id="ref-TT2026a"></a>Tyler Technologies (2026). Socrata Open Data API (SODA): Queries using SODA. [dev.socrata.com/docs/queries](https://dev.socrata.com/docs/queries/)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
