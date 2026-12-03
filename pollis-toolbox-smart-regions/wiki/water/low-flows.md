# Low Flows

## Daily Flows of France's Rivers

Hub'Eau's API of hydrometry gives the gauging stations of France's network of river measurements and, on their whole record, back to 1900 for some stations, the daily and monthly mean flows elaborated from their observations ([Hub'Eau (2026c)](#ref-Hub2026c)). The functions `river_gauges` and `river_flows` of SmartRegions.jl read the gauges in a box and the daily mean flows of one; the tab River Low Flows of Water Resources and Irrigation reads the gauges within the Radius of the place and the flows of the Gauge, or of the nearest gauge in service that opened 30 years ago or more.

## Indices of Low Flows

Smakhtin reviewed the hydrology of low flows, among them the indices that describe the low flows of a river, the flow-duration curve and the frequency of the yearly minimum flows ([Smakhtin (2001)](#ref-Sma2001a)). The minimum annual mean flow over n consecutive days, the VCN, describes a low water over a short period, three days for the VCN3, while the QMNA is the lowest of the year's monthly mean flows, over calendar months rather than any 30 consecutive days ([Office français de la biodiversité (2026)](#ref-OFB2026a)). The function `low_flows` of SmartRegions.jl gives the VCN3, the VCN10, the QMNA and its month of each calendar year with a flow on every day; the tab River Low Flows of Water Resources and Irrigation lists them for the last fifteen complete years, and the Next Step Low Flows Year by Year draws them for every year.

## The QMNA5 and a Tenth of the Mean Flow

The lowest monthly mean flow of a year of dry quinquennial frequency, the QMNA5, is, with a tenth of the mean flow, a statistical indicator of low flows that French regulation on water defines (article R214-1 of the Code de l'environnement); it needs long series, of more than 25 years, to be computed reliably ([Lang (2017)](#ref-Lan2017a)). From a sample of a low-flow index, the values of given return periods are computed ([Office français de la biodiversité (2026)](#ref-OFB2026a)). The function `dry_quantile` of SmartRegions.jl reads the QMNA5 from the yearly QMNA of the complete years as the value a year falls below once in five years, by their empirical distribution with the Weibull plotting position; the tab River Low Flows of Water Resources and Irrigation gives it beside a tenth of the mean flow, and marks the years whose QMNA fell below it.

## The Flow-Duration Curve

A flow-duration curve is the complement of the cumulative distribution function of the daily, or other, flows of a river: the share of time each flow is equalled or exceeded; its uses include hydropower planning, water quality management, habitat suitability and low-flow augmentation ([Vogel and Fennessey (1994)](#ref-VF1994a)). The function `flow_duration` of SmartRegions.jl computes it from the daily flows of the whole record with the Weibull plotting position; the tab River Low Flows of Water Resources and Irrigation gives the flows exceeded 50%, 90% and 95% of the time, and the Next Step Flow-Duration Curve draws it on a logarithmic scale of flow.

## A Curve That Depends on the Record

Flow-duration curves are sometimes criticised because their interpretation depends on the period of record on which they are based; Vogel and Fennessey treat the flow-duration curve of each year as a sample, which gives confidence intervals and recurrence intervals ([Vogel and Fennessey (1994)](#ref-VF1994a)). The tab River Low Flows of Water Resources and Irrigation draws the curve of the whole record, so a record of dry or wet decades shifts it.

## The Trend of the VCN10

The tab River Low Flows of Water Resources and Irrigation tests the yearly VCN10 for a trend by the Mann-Kendall test ([Mann (1945)](#ref-Man1945a); [Kendall (1975)](#ref-Ken1975a)) and gives Sen's slope in l/s a year ([Sen (1968)](#ref-Sen1968a)), as Groundwater Levels does for the level of a well; the wiki Groundwater Trends describes both. The Next Step Driest Years lists the ten years of lowest QMNA, with their VCN3 and the month of the lowest flow.

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Groundwater Trends](groundwater-trends.md) · [Water Withdrawals](water-withdrawals.md)
