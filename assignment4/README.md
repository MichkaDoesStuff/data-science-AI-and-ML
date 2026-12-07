# Heuristic Search for the Travelling Salesperson Problem

I compared nearest neighbour, simulated annealing, and a genetic algorithm on TSPLIB instances. Each method searches for a short closed tour that visits every city once. I measured tour length as a percentage above the known optimum and tracked how solution quality varied across runs.

- Implementations, experiment settings, plots, and results. [Project notebook](heuristic-search-tsp.ipynb)

## Methodology

1. **Established a baseline.** I ran the deterministic nearest-neighbour heuristic from every starting city and kept the shortest tour.
2. **Compared simulated annealing settings.** I tested swap and inversion moves, calibrated the starting temperature to a target acceptance probability, and compared search budgets. I used the cost and acceptance traces to see how the search changed as it cooled.
3. **Compared genetic algorithm settings.** I used tournament selection, order crossover, and inversion mutation on permutations of cities. I varied population size, mutation probability, tournament size, and the evaluation budget, then used cost and edge-diversity traces to compare runs.
4. **Tested transfer and restarts.** I selected both configurations on `st70` and kept the settings fixed for `eil76`, `pr76`, `eil51`, and `rat99`. On `pr76`, I also tracked the best tour retained over ten independent runs.

## Saved results

Both stochastic methods had lower median gaps than nearest neighbour on all five instances. The selected annealing configuration had the lowest median gap on each instance. On `pr76`, its median gap was **1.480%**, compared with **7.328%** for the genetic algorithm and **21.04%** for nearest neighbour. Retaining the best of ten runs reduced those first two gaps to **0.887%** and **2.377%**, respectively. These comparisons apply to the tested instances and settings.

## Running the notebook

Open the notebook in Jupyter or Colab with NumPy, pandas, and Matplotlib installed. The notebook reads the TSPLIB files from a local `data/` folder when available and downloads missing files on the first run. The saved output includes the full experiment results.
