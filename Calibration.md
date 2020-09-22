The calibration function is designed for automated calibration with TG and FTIR data from the decomposition of solids as described by [Gabriela Hotová and Václav Slovák](https://www.sciencedirect.com/science/article/abs/pii/S004060311630034X).

# Calibration modes
## max
This mode assumes, that each of the supplied gases accounts solely for the mass loss of one decomposition step. Parallel release of other gases as well as side reactions are not considered.

## co_oxi
This mode assumes, that carbon monoxide is partly oxidized to carbon dioxide.

## iter
This mode accomdates for the parallel release of different gases during the same decomposition step and assumes, that the sum of released gases accounts for the mass loss during that decomposition step.