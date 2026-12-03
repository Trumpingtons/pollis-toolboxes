# Drinking Water

## The Sanitary Checks of Drinking Water in France

In France, the water distributed for human consumption is checked by sampling, and the ministry in charge of health publishes the results of these sanitary checks on data.gouv.fr. Hub'Eau's API of the quality of drinking water distributes them: for each commune, the samples taken in its distribution networks, the result of each parameter measured in each sample, with the quality limit and the quality reference of the parameter, and the conformity of each sample ([Hub'Eau (2026)](#ref-Hub2026a)). The European Union's drinking water directive sets the minimum requirements for the microbiological, chemical and indicator parameters of water intended for human consumption, their monitoring, and remedial action when they are not met ([European Parliament and Council of the European Union (2020)](#ref-EPCEU2020a)).

## How Drinking Water Reads the Checks

The function `drinking_water` of SmartRegions.jl reads the results of the Commune in the Year from Hub'Eau, a month at a time, keeps them in the folder urbanclimate, and writes the table `water`: the sample and its time, the parameter and its code, the value, the result as written, the unit, the quality limit and reference as Hub'Eau writes them, the network and the distributor, the conclusion on the sample, and the four conformity flags of the sample. Hub'Eau writes a limit or reference with its bound and unit, such as <=50 mg/L or >=6,5 et <=9 unité pH, with decimal commas; Drinking Water reads the lower and upper bounds from them into the table `checks`.

## Quality Limits and Quality References

Hub'Eau gives, for each parameter, a quality limit, a quality reference, or both ([Hub'Eau (2026)](#ref-Hub2026a)). In the drinking water directive, the microbiological and chemical parameters have parametric values that water must meet, and the indicator parameters, such as coliform bacteria, colour, turbidity or conductivity, have values set for monitoring ([European Parliament and Council of the European Union (2020)](#ref-EPCEU2020a)). A result outside a reference does not make the sample non-conforming to the limits; the conclusion on the sample says what was found and, often, whether a later sample confirmed it.

## The Conformity of a Sample

Each sample carries four flags: its conformity to the bacteriological quality limits, to the physico-chemical quality limits, and to the bacteriological and physico-chemical quality references. Each flag is C, conforming; N, not conforming; D, conforming under a derogation; or S, no parameter of that kind was measured ([Hub'Eau (2026)](#ref-Hub2026a)). Drinking Water counts, for each flag, the samples with C or D among those with C, D or N.

## Results Outside the Limits and References

Drinking Water lists the results whose value lies beyond a bound of the limit or reference of its row, in the table `outside`, with the kind, limit or reference. A result written as below a threshold of quantification, such as <0,5, is not counted as measured. Results Outside the Limits and References gives each with its date, network and the conclusion on the sample; Key Parameters gives the results of parameters most watched, such as Escherichia coli, enterococci, nitrates, free chlorine, turbidity, pH and conductivity, with every limit and reference written for them, which can differ between points of sampling. Networks gives the samples of each distribution network, or mix of networks, and the share complying.

## References

<a id="ref-EPCEU2020a"></a>European Parliament and Council of the European Union (2020). Directive (EU) 2020/2184 of the European Parliament and of the Council of 16 December 2020 on the quality of water intended for human consumption (recast). *Official Journal of the European Union*, L 435, 1–62. [eur-lex.europa.eu/eli/dir/2020/2184/oj](https://eur-lex.europa.eu/eli/dir/2020/2184/oj)

<a id="ref-Hub2026a"></a>Hub'Eau (2026). API Qualité de l'eau potable. [hubeau.eaufrance.fr/page/api-qualite-eau-potable](https://hubeau.eaufrance.fr/page/api-qualite-eau-potable)

## See Also
- [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md) · [Air Quality](air-quality.md)
