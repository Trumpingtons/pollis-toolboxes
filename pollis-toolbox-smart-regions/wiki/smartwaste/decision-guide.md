# Smart Waste and Circular Economy — Decision Guide

## Which Tab of Smart Waste and Circular Economy to Use

| Question | Tab | Data |
|---|---|---|
| How often are smart bins emptied, how full are they then, and how fast do they fill? | Bin Sensors | Wyndham City Council's daily fill levels of its smart bins ([Wyndham City Council (2023)](#ref-WCC2023a)) |
| How long is a round that serves only the bins due on a day, beside a round of every bin? | Collection Route | The same fill levels, and OpenStreetMap's streets |
| How much refuse, paper, MGP and organics does a district of New York City set out, through the years and the seasons? | Waste Tonnage | The Department of Sanitation's monthly tonnage ([New York City Department of Sanitation (2026)](#ref-NYCDS2026a)) |
| How much municipal waste does a European country generate, how is it treated, and how far is it from the EU's targets? | Municipal Waste | Eurostat's municipal waste and recycling rate ([Eurostat (2026d)](#ref-Eur2026d); [Eurostat (2026e)](#ref-Eur2026e)) |
| How much of the materials a European country uses comes from recycled waste, and how much of its packaging is recycled? | Circular Economy | Eurostat's circular material use rate and packaging waste ([Eurostat (2026g)](#ref-Eur2026g); [Eurostat (2026f)](#ref-Eur2026f)) |

## Choosing the Stream of Bin Sensors

Wyndham City Council's smart bins stand at their sites in pairs, mostly a bin of general waste beside a bin of recycling, which the description of each bin tells apart ([Wyndham City Council (2023)](#ref-WCC2023a)). Stream sets which bins Bin Sensors measures: the general waste bins, the recycling bins, or all of them. General and Recycling sets the two bins of each site side by side whatever the Stream, from the table `cycles` of the bins measured.

## Choosing the Day and the Due Level of Collection Route

The Day is a day of Wyndham's record, from 26 June 2018 to 3 May 2021; A Month of Rounds gives the days of its month with readings and with bins due. Due At sets when a bin is due: at the bin's own threshold, at which it reports itself full, or at a fullness of 6, 8 or 10 out of 10. A lower level serves more sites each day, and bins less full; a higher level serves fewer sites, and leaves bins full for longer, which Fullness When Emptied measures in the readings. Due Levels gives the mean sites due a day and the minutes of the rounds over the month for each level. The Start Site is where the round starts and ends; Snapping Check lists the sites.

## Choosing the District of Waste Tonnage

The District is a community district of New York City, written as its borough and its number, such as Brooklyn 06, Manhattan 03, Queens 07 or Bronx 01; Districts lists the 59 districts with their tons and their share diverted in the last full year ([New York City Department of Sanitation (2026)](#ref-NYCDS2026a)). From Year sets the first year shown, from 1990: a later year gives a shorter table and charts that show the recent months more clearly.

## Choosing the Country and the Years of Municipal Waste and Circular Economy

The Country is its code as Eurostat writes it, such as PT, ES, FR, DE, IT, NL, PL, SE, or EL for Greece; the tables also give countries outside the European Union and the aggregate EU27_2020, and Countries lists those with a value ([Eurostat (2026d)](#ref-Eur2026d); [Eurostat (2026g)](#ref-Eur2026g)). From Year sets the first year shown. The targets of the directives bear on the years 2025, 2030 and 2035 ([European Parliament and Council of the European Union (2018a)](#ref-EPCEU2018a); [European Parliament and Council of the European Union (2018b)](#ref-EPCEU2018b); [European Parliament and Council of the European Union (2018c)](#ref-EPCEU2018c)); the last year of Eurostat's tables is given by Municipal Waste and Circular Economy, and Flags of the Data marks the provisional values.

## References

<a id="ref-EPCEU2018a"></a>European Parliament and Council of the European Union (2018a). Directive (EU) 2018/851 of the European Parliament and of the Council of 30 May 2018 amending Directive 2008/98/EC on waste. *Official Journal of the European Union*, L 150, 109–140. [eur-lex.europa.eu/eli/dir/2018/851/oj](https://eur-lex.europa.eu/eli/dir/2018/851/oj)

<a id="ref-EPCEU2018b"></a>European Parliament and Council of the European Union (2018b). Directive (EU) 2018/852 of the European Parliament and of the Council of 30 May 2018 amending Directive 94/62/EC on packaging and packaging waste. *Official Journal of the European Union*, L 150, 141–154. [eur-lex.europa.eu/eli/dir/2018/852/oj](https://eur-lex.europa.eu/eli/dir/2018/852/oj)

<a id="ref-EPCEU2018c"></a>European Parliament and Council of the European Union (2018c). Directive (EU) 2018/850 of the European Parliament and of the Council of 30 May 2018 amending Directive 1999/31/EC on the landfill of waste. *Official Journal of the European Union*, L 150, 100–108. [eur-lex.europa.eu/eli/dir/2018/850/oj](https://eur-lex.europa.eu/eli/dir/2018/850/oj)

<a id="ref-Eur2026d"></a>Eurostat (2026d). Municipal waste by waste management operations (env_wasmun). [ec.europa.eu/eurostat/databrowser/view/env_wasmun/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_wasmun/default/table)

<a id="ref-Eur2026e"></a>Eurostat (2026e). Recycling rate of municipal waste (cei_wm011). [ec.europa.eu/eurostat/databrowser/view/cei_wm011/default/table](https://ec.europa.eu/eurostat/databrowser/view/cei_wm011/default/table)

<a id="ref-Eur2026f"></a>Eurostat (2026f). Packaging waste by waste management operations (env_waspac). [ec.europa.eu/eurostat/databrowser/view/env_waspac/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_waspac/default/table)

<a id="ref-Eur2026g"></a>Eurostat (2026g). Circular material use rate (env_ac_cur). [ec.europa.eu/eurostat/databrowser/view/env_ac_cur/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_ac_cur/default/table)

<a id="ref-NYCDS2026a"></a>New York City Department of Sanitation (2026). DSNY Monthly Tonnage Data. [data.cityofnewyork.us/City-Government/DSNY-Monthly-Tonnage-Data/ebb7-mvp5](https://data.cityofnewyork.us/City-Government/DSNY-Monthly-Tonnage-Data/ebb7-mvp5)

<a id="ref-WCC2023a"></a>Wyndham City Council (2023). Wyndham Smart Bin Daily Fill level. [data.gov.au/data/dataset/wyndham-smart-bin-fill-level-historical](https://data.gov.au/data/dataset/wyndham-smart-bin-fill-level-historical)

## See Also
- [Diagnostics](diagnostics.md) · [Overview](overview.md) · [Factsheet](factsheet.md) · [Bin Sensors](bin-sensors.md) · [Collection Rounds](collection-rounds.md) · [Waste Tonnage](waste-tonnage.md) · [Municipal Waste](municipal-waste.md) · [Circular Economy](circular-economy.md)
