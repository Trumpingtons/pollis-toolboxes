# Growth Simulation

## Cellular Automata of Urban Growth

A cellular automaton divides land into cells whose state changes by rules that depend on the states of their neighbours. White and Engelen developed one to model the spatial structure of urban land use over time, and found that for realistic parameter values it produces fractal land-use structures like those of US cities ([White and Engelen (1993)](#ref-WE1993a)). Clarke, Hoppen and Gaydos built a cellular automaton of urban growth from topography, road networks and existing settlement, whose control parameters modify themselves during periods of rapid growth or stagnation ([Clarke, Hoppen and Gaydos (1997)](#ref-CHG1997a)). The tab Growth Simulation of Land Use and Spatial Planning builds a simpler one on the 100 m grids of built-up surface of the Global Human Settlement Layer.

## Calibrating the Automaton on Observed Growth

Wu noted that the calibration of cellular automata had been largely heuristic, and developed a stochastic cellular automaton whose initial probability of conversion is derived from observed sequential land use data and updated by the strength of neighbourhood development ([Wu (2002)](#ref-Wu2002a)). The tab Growth Simulation of Land Use and Spatial Planning fits, with the function `growth_model` of SmartRegions.jl, a logistic regression of the conversion of the cells not built at the From Epoch to built at the To Epoch, on the share of their built neighbours (`neighbour_share`) and their distance from the place.

## Built Cells From the Grid of Built-Up Surface

The grid of built-up surface of the Global Human Settlement Layer gives the square metres built in each cell of 100 m for each epoch from 1975 to 2030 ([Pesaresi and Politis (2023)](#ref-PP2023a)). The tab Growth Simulation of Land Use and Spatial Planning reads a square of cells around the place with the function `ghsl_grid` of SmartRegions.jl, and counts a cell as built when its built-up surface reaches the Built From share of the cell's 10,000 m². The Next Step Grid Check counts the cells near that level, whose state a different level would change.

## Running the Automaton

From the To Epoch, the tab Growth Simulation of Land Use and Spatial Planning builds, with the function `grow_built` of SmartRegions.jl, as many cells as were observed to be built by the Check Epoch, in steps of five years: in each step an equal part of them goes to the cells not yet built with the highest probability of conversion, and the shares of built neighbours are computed again before the next step. The quantity of growth is thus taken from the observation, and the automaton decides only its location.

## Validating by the Figure of Merit

Pontius and colleagues compared the input, output and validation maps of several models of land change through three maps, the reference map of the initial time, the reference map of the subsequent time and the prediction map, with the figure of merit among the measures of agreement between the change observed and the change predicted ([Pontius et al. (2008)](#ref-PBCCD...2008a)). The figure of merit is the hits, the cells changed in both, over the hits, misses and false alarms together; the function `figure_of_merit` of SmartRegions.jl computes it with the producer's and user's accuracies. The tab Growth Simulation of Land Use and Spatial Planning prints beside it the figure of merit that the same number of cells built at random among those not built would give on average.

## The Neighbourhood

The neighbourhood of a cell in the tab Growth Simulation of Land Use and Spatial Planning is the square of cells within one, two or three cells of it in each direction, the cell itself left out. The Next Step Neighbourhoods calibrates the automaton anew with each of the three and compares their figures of merit, and Conversion Probabilities gives the probabilities of the calibrated model by share of built neighbours and distance.

## Growth Ahead

The Next Step Growth Ahead of Growth Simulation refits the automaton on the To and Check Epochs and runs it for two steps of five years from the Check Epoch, at the pace of the cells built between those epochs. The epochs after 2020 of the Global Human Settlement Layer are themselves projected ([European Commission (2024)](#ref-EC2024a)), and the automaton's cells are where its rule would put the growth, not a forecast of its quantity.

## References

<a id="ref-CHG1997a"></a>Clarke, K. C., Hoppen, S. and Gaydos, L. (1997). A Self-Modifying Cellular Automaton Model of Historical Urbanization in the San Francisco Bay Area. *Environment and Planning B: Planning and Design*, 24(2), 247–261. [doi:10.1068/b240247](https://doi.org/10.1068/b240247)

<a id="ref-EC2024a"></a>European Commission (2024). *GHSL Data Package 2023*. Luxembourg: Publications Office of the European Union. [doi:10.2760/098587](https://doi.org/10.2760/098587)

<a id="ref-PP2023a"></a>Pesaresi, M. and Politis, P. (2023). GHS-BUILT-S R2023A - GHS built-up surface grid, derived from Sentinel2 composite and Landsat, multitemporal (1975-2030). [doi:10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA](https://doi.org/10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA)

<a id="ref-PBCCD...2008a"></a>Pontius, R. G., Boersma, W., Castella, J.-C., Clarke, K., de Nijs, T., Dietzel, C., Duan, Z., Fotsing, E., Goldstein, N., Kok, K., Koomen, E., Lippitt, C. D., McConnell, W., Mohd Sood, A., Pijanowski, B., Pithadia, S., Sweeney, S., Trung, T. N., Veldkamp, A. T. and Verburg, P. H. (2008). Comparing the input, output, and validation maps for several models of land change. *The Annals of Regional Science*, 42(1), 11–37. [doi:10.1007/s00168-007-0138-2](https://doi.org/10.1007/s00168-007-0138-2)

<a id="ref-WE1993a"></a>White, R. and Engelen, G. (1993). Cellular Automata and Fractal Urban Form: A Cellular Modelling Approach to the Evolution of Urban Land-Use Patterns. *Environment and Planning A: Economy and Space*, 25(8), 1175–1199. [doi:10.1068/a251175](https://doi.org/10.1068/a251175)

<a id="ref-Wu2002a"></a>Wu, F. (2002). Calibration of stochastic cellular automata: the application to rural-urban land conversions. *International Journal of Geographical Information Science*, 16(8), 795–818. [doi:10.1080/13658810210157769](https://doi.org/10.1080/13658810210157769)

## See Also
- [Factsheet](factsheet.md) · [Overview](overview.md) · [Urban Growth](urban-growth.md) · [Diagnostics](diagnostics.md) · [Decision Guide](decision-guide.md)
