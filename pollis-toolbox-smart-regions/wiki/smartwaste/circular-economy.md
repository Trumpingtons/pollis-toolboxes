# Circular Economy

## Definitions of the Circular Economy

Kirchherr, Reike and Hekkert gathered 114 definitions of the circular economy, coded them on 17 dimensions, and found it most frequently depicted as a combination of reduce, reuse and recycle activities, while it was often not highlighted that it necessitates a systemic shift; the main aim of the circular economy was considered to be economic prosperity, followed by environmental quality ([Kirchherr, Reike and Hekkert (2017)](#ref-KRH2017a)). The tab Circular Economy of Smart Waste and Circular Economy measures two of its parts in a European country: how much of the materials it uses comes from recycled waste, and how much of its packaging is recycled.

## The Circular Material Use Rate

Eurostat's circular material use rate is the share of the material resources used in a country that comes from recycled waste materials: the circular use of materials as a percentage of the overall material use, each year, in per cent ([Eurostat (2026g)](#ref-Eur2026g)). Circular Economy reads the table env_ac_cur of every country with the function `eurostat` of SmartRegions.jl ([Eurostat (2026b)](#ref-Eur2026b)) and writes the table `circular`: the country, the year, the rate and its flag. It gives the rate of the Country each year from the From Year beside the EU's; Circular Material Use Through the Years draws both, and Countries gives every country of the table in the last year with a rate, the highest first.

## Eurostat's Packaging Waste

Eurostat publishes the packaging waste generated, recovered and recycled in the countries of Europe each year, by material, paper and cardboard, plastic, wood, metals, aluminium, ferrous metals, glass and other, in tonnes and kilograms per inhabitant, with the recovery and recycling rates, among them the recycling rates by the calculation rules of the targets for 2025 and onwards ([Eurostat (2026f)](#ref-Eur2026f)). Circular Economy reads the table env_waspac of every country and writes the table `packaging`: the country, the year, the material, the operation, the unit, the value and its flag. It gives, for the last year with a recycling rate of the Country, the recycling rate of all packaging and of each material, and the kilograms per inhabitant recycled.

## The Targets for Recycling Packaging

Directive (EU) 2018/852, which amended the European Union's directive on packaging and packaging waste, sets targets for the recycling of packaging waste by 2025 and by 2030, for all packaging and for plastic, wood, ferrous metals, aluminium, glass and paper and cardboard, with rules for calculating them ([European Parliament and Council of the European Union (2018b)](#ref-EPCEU2018b)). Circular Economy and Packaging by Material set the Country's recycling rate of each material beside its targets: all packaging 65% by 2025 and 70% by 2030; plastic 50% and 55%; wood 25% and 30%; ferrous metals, which the panel labels steel, 70% and 80%; aluminium 50% and 60%; glass 70% and 75%; paper and cardboard 75% and 85%.

## Two Rules for the Recycling Rate of Packaging

Eurostat's table of packaging waste gives the recycling rate as a percentage and, for some countries and years, by the calculation rules of the targets for 2025 and onwards ([Eurostat (2026f)](#ref-Eur2026f)). Circular Economy shows the rate by the rules of the 2025 targets where Eurostat gives it, and the percentage otherwise. Packaging Rates and Rules gives both for all packaging and for plastic, each year from the From Year, and counts the rows in which they differ.

## Packaging per Inhabitant

A recycling rate divides the packaging recycled by the packaging generated, and says nothing of how much packaging a country generates. Packaging per Inhabitant gives the kilograms of packaging generated and recycled per inhabitant in the Country and in the EU in the last year, by material ([Eurostat (2026f)](#ref-Eur2026f)). Save Circular Economy as CSV writes the circular material use rate of every country and year to the folder smartwaste.

## References

<a id="ref-EPCEU2018b"></a>European Parliament and Council of the European Union (2018b). Directive (EU) 2018/852 of the European Parliament and of the Council of 30 May 2018 amending Directive 94/62/EC on packaging and packaging waste. *Official Journal of the European Union*, L 150, 141–154. [eur-lex.europa.eu/eli/dir/2018/852/oj](https://eur-lex.europa.eu/eli/dir/2018/852/oj)

<a id="ref-Eur2026b"></a>Eurostat (2026b). API Getting Started: SDMX 2.1. [ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access/api-getting-started/sdmx2.1](https://ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access/api-getting-started/sdmx2.1)

<a id="ref-Eur2026f"></a>Eurostat (2026f). Packaging waste by waste management operations (env_waspac). [ec.europa.eu/eurostat/databrowser/view/env_waspac/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_waspac/default/table)

<a id="ref-Eur2026g"></a>Eurostat (2026g). Circular material use rate (env_ac_cur). [ec.europa.eu/eurostat/databrowser/view/env_ac_cur/default/table](https://ec.europa.eu/eurostat/databrowser/view/env_ac_cur/default/table)

<a id="ref-KRH2017a"></a>Kirchherr, J., Reike, D. and Hekkert, M. (2017). Conceptualizing the circular economy: An analysis of 114 definitions. *Resources, Conservation and Recycling*, 127, 221–232. [doi:10.1016/j.resconrec.2017.09.005](https://doi.org/10.1016/j.resconrec.2017.09.005)

## See Also
- [Overview](overview.md) · [Municipal Waste](municipal-waste.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
