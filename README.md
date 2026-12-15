# Soldering Head Path Optimization with a Genetic Algorithm



## Problem
An automated soldering head must visit every component on a PCB exactly once and return to its starting point, while minimizing the total travel distance. This is modeled as a Travelling Salesman Problem (TSP) with Euclidean distances.

## Genetic Algorithm
| Element | Choice |
|---|---|
| Representation | Permutation of component indices |
| Fitness | Total tour length (minimized) |
| Selection | Tournament (T = 3) |
| Crossover | Order Crossover (OX1) |
| Mutation | Swap |
| Replacement | Offspring + elitism (best individual kept) |

The two parents of a pair are different tours, and the notebook avoids reusing the same couple within a generation (up to 20 attempts).

## Dataset
50 components: the 5 given in the practical work, plus 45 random points (fixed seed).

## Files
- `tp.ipynb`: Python implementation, parameter tuning and final run.
- `ga_soldering_lab.html`: interactive interface (a separate JavaScript version of the GA).

## How to run
**Notebook:** open it in Google Colab and choose `Runtime > Run all`. The tuning step takes several minutes.

**Interface:** download `ga_soldering_lab.html` and open it in a web browser. It lets you change the parameters while the algorithm runs, and also offers inversion mutation as a bonus.

## Parameter tuning
One parameter is varied at a time, with 15 independent runs per value.

| Parameter | Values tested |
|---|---|
| Population size | 20, 50, 100 |
| Generations | 100, 500, 1000 |
| Crossover rate | 0.6, 0.8, 0.9 |
| Mutation rate | 0.1, 0.15, 0.2 |

The results are shown in the notebook outputs.

## Requirements
Python 3 with `numpy`, `pandas`, `matplotlib` and `IPython` (all preinstalled in Colab).
