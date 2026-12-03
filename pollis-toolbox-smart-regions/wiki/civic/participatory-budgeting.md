# Participatory Budgeting

## Participatory Budgeting

Cabannes described participatory budgeting in Brazil and elsewhere as a significant area of innovation in democracy and local development, from the experience of 25 municipalities in Latin America and Europe, analysing the funds considered, the control and involvement of citizens, the relationship with local government, the institutionalisation and the sustainability of the process ([Cabannes (2004)](#ref-Cab2004a)). The tab Participatory Budgeting of Access to Public Services and Citizen Engagement reads the ballots of one city's process.

## Cambridge's Ballots

The City of Cambridge, Massachusetts, publishes the projects on the final ballot of each cycle of its participatory budgeting since 2014–2015, with their votes, their costs estimated by City staff, whether they won, the capital budget year of the winners and their place; residents 12 years of age and older are eligible to vote ([City of Cambridge Budget Department (2026)](#ref-CCBD2026a)). The function `cambridge_budgeting` of SmartRegions.jl reads them through the Socrata Open Data API ([Tyler Technologies (2026)](#ref-TT2026a)). The tab Participatory Budgeting of Access to Public Services and Citizen Engagement lists the projects of the Cycle with their votes, costs and votes per $1,000.

## Voting Rules for a Budget

Goel and colleagues scrutinised the voting method used in practice in participatory budgeting, underlined its drawbacks, and introduced knapsack voting, in which voters choose projects within the budget ([Goel et al. (2019)](#ref-GKSA2019a)). The function `budget_allocation` of SmartRegions.jl allocates a budget from the votes of the projects by two rules: the greedy rule, which takes the projects in order of their votes and funds each that fits in what is left of the budget, and the utilitarian rule, which funds the projects whose votes add up to the most among those whose costs fit in the budget.

## Do the Winners Follow the Greedy Rule?

Cambridge's data give the cost and votes of each project but not the budget of the cycle ([City of Cambridge Budget Department (2026)](#ref-CCBD2026a)). The Next Step Ballot Check of Participatory Budgeting takes as the budget the cost of the projects that won, funds the projects by the greedy rule from it, and compares them with the winners; Cycles Compared does it for every cycle. A budget larger than the cost of the winners, with what is left unspent, could fund the same projects.

## Greedy and Utilitarian Rules Compared

The utilitarian rule can fund several cheaper projects in place of one expensive project with more votes than any of them, and so reach more votes in all from the same budget. The Next Step Rules Compared of Participatory Budgeting gives the projects, votes and costs of the two rules from the cost of the winners, beside the winners, and Winners and Costs sets the median cost and votes of the projects that won beside those that did not, over every cycle.

## References

<a id="ref-Cab2004a"></a>Cabannes, Y. (2004). Participatory budgeting: a significant contribution to participatory democracy. *Environment and Urbanization*, 16(1), 27–46. [doi:10.1630/095624704323026133](https://doi.org/10.1630/095624704323026133)

<a id="ref-CCBD2026a"></a>City of Cambridge Budget Department (2026). Participatory Budgeting Final Ballot Projects. [data.cambridgema.gov/Budget-Finance/Participatory-Budgeting-Final-Ballot-Projects/uhwd-9y6q](https://data.cambridgema.gov/Budget-Finance/Participatory-Budgeting-Final-Ballot-Projects/uhwd-9y6q)

<a id="ref-GKSA2019a"></a>Goel, A., Krishnaswamy, A. K., Sakshuwong, S. and Aitamurto, T. (2019). Knapsack Voting for Participatory Budgeting. *ACM Transactions on Economics and Computation*, 7(2), 1–27. [doi:10.1145/3340230](https://doi.org/10.1145/3340230)

<a id="ref-TT2026a"></a>Tyler Technologies (2026). Socrata Open Data API (SODA): Queries using SODA. [dev.socrata.com/docs/queries](https://dev.socrata.com/docs/queries/)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
