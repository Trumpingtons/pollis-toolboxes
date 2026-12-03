# Municipal Waste

## Eurostat's Municipal Waste by Waste Management Operation

Eurostat publishes the municipal waste generated and treated in the countries of Europe each year, in thousands of tonnes and in kilograms per inhabitant, by waste management operation: treatment, landfill and other disposal, incineration with and without energy recovery, material recycling, composting and digestion, and preparing for re-use ([Eurostat (2026d)](#ref-Eur2026d)). Its indicator of the circular economy monitoring framework gives the recycling rate of municipal waste: the share of the municipal waste generated that is recycled, by material recycling, composting and anaerobic digestion, in per cent ([Eurostat (2026e)](#ref-Eur2026e)). The tab Municipal Waste of Smart Waste and Circular Economy reads both.

## How Municipal Waste Reads Eurostat's Tables

The function `eurostat` of SmartRegions.jl reads a table of Eurostat's SDMX 2.1 API, selected by a key of one value for each dimension of the table, separated by dots, an empty value selecting every value ([Eurostat (2026b)](#ref-Eur2026b)), as SDMX-CSV into DuckDB. Municipal Waste reads the annual series of every country of env_wasmun and cei_wm011 and writes the table `municipal`: a row for each country, year, operation and unit, with the value and its flag. It writes from it the table `treatment`: for each country and year, the kilograms per inhabitant generated, recycled as material, composted or digested, incinerated, with or without energy recovery, and landfilled or otherwise disposed of, and the recycling rate.

## The Treatment of a Country's Waste

Municipal Waste gives, for each year from the From Year, the kilograms per inhabitant the Country generated and treated by each operation, the share of the waste generated landfilled or otherwise disposed of, by weight, and the recycling rate of the Country and of the EU ([Eurostat (2026d)](#ref-Eur2026d); [Eurostat (2026e)](#ref-Eur2026e)). Treatment Through the Years draws the kilograms recycled, composted, incinerated and landfilled, stacked; Recycling Rate Against the Targets draws the recycling rate of the Country and of the EU with the targets of 2025, 2030 and 2035. Countries gives every country of the tables in the last year with a recycling rate: the waste generated per inhabitant, the recycling rate and the share landfilled.

## The Targets for Recycling Municipal Waste

Directive (EU) 2018/851, which amended the European Union's waste framework directive, sets targets for the preparing for re-use and the recycling of municipal waste of at least 55% by weight by 2025, 60% by 2030 and 65% by 2035, with rules for calculating them ([European Parliament and Council of the European Union (2018a)](#ref-EPCEU2018a)). Gap to the Targets gives the last recycling rate of the Country beside the three targets, and the points that separate it from each. The recycling rate of Eurostat's indicator is the share of the municipal waste generated that is recycled ([Eurostat (2026e)](#ref-Eur2026e)); the directive's rules for calculating its targets set what counts as recycled.

## The Target for Landfill

Directive (EU) 2018/850, which amended the European Union's landfill directive, restricts the landfill of waste suitable for recycling or other recovery, and sets the reduction of the municipal waste landfilled to 10% or less of the municipal waste generated, by weight, by 2035, with rules for calculating it ([European Parliament and Council of the European Union (2018c)](#ref-EPCEU2018c)). Municipal Waste and Gap to the Targets give the share of the Country's waste generated that Eurostat's table reports as landfilled or otherwise disposed of ([Eurostat (2026d)](#ref-Eur2026d)), beside the target of 10%; the operation of the table includes other disposal as well as landfill.

## Flags of Eurostat's Values

Eurostat marks some values with flags, among them b, a break in the time series, d, a definition that differs, e, an estimate, p, a provisional value, and i, a value imputed by Eurostat or other receiving agencies. Flags of the Data lists the values of the Country from the From Year that carry a flag, with their operation and unit; a break in the time series means that the values before and after it are not fully comparable. Save Municipal Waste as CSV writes the table `treatment` of every country and year to the folder smartwaste.

## References

<a id="ref-EPCEU2018a"></a>European Parliament and Council of the European Union (2018a). Directive (EU) 2018/851 of the European Parliament and of the Council of 30 May 2018 amending Directive 2008/98/EC on waste. *Official Journal of the European Union*, L 150, 109–140. [eur-lex.europa.eu/eli/dir/2018/851/oj](https://eur-lex.europa.eu/eli/dir/2018/851/oj)

<a id="ref-EPCEU2018c"></a>European Parliament and Council of the European Union (2018c). Directive (EU) 2018/850 of the European Parliament and of the Council of 30 May 2018 amending Directive 1999/31/EC on the landfill of waste. *Official Journal of the European Union*, L 150, 100–108. [eur-lex.europa.eu/eli/dir/2018/850/oj](https://eur-lex.europa.eu/eli/dir/2018/850/oj)

<a id="ref-Eur2026b"></a>Eurostat (2026b). API Getting Started: SDMX 2.1. [ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access/api-getting-started/sdmx2.1](https://ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access/api-getting-started/sdmx2.1)

<a id="ref-Eur2026d"></a>Eurostat (2026d). Municipal waste by waste management operations (env_wasmun). [ec.europa.eu/eurostat/databrowser/view/env_wasmun/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_wasmun/default/table)

<a id="ref-Eur2026e"></a>Eurostat (2026e). Recycling rate of municipal waste (cei_wm011). [ec.europa.eu/eurostat/databrowser/view/cei_wm011/default/table](https://ec.europa.eu/eurostat/databrowser/view/cei_wm011/default/table)

## See Also
- [Overview](overview.md) · [Circular Economy](circular-economy.md) · [Waste Tonnage](waste-tonnage.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
