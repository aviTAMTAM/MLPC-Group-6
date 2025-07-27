
# Smart Grid Optimization using Genetic Algorithm with Parallelization

## Overview
This project implements a **Genetic Algorithm (GA)** to optimize energy distribution in a **Smart Grid System**, using parallel computing for improved performance. The algorithm aims to minimize energy cost and resource constraint violations while allocating energy from different renewable sources (solar, wind, and hydro) to various grid nodes over a 24-hour period.

## Features
- **Dataset-driven energy allocation:** Uses real-like demand and availability data.
- **Genetic Algorithm:** 
  - Custom chromosome representation for energy allocation per node.
  - Fitness function penalizes resource constraint violations.
  - Selection, crossover, and mutation operators implemented.
- **Parallel Processing:** Utilizes Python's `multiprocessing` to evaluate populations in parallel for faster convergence.
- **Visualization:** Generates plots for demand, availability, and optimization performance.

## Technologies Used
- Python 3
- **Libraries:** `numpy`, `pandas`, `matplotlib`, `seaborn`, `multiprocessing`, `psutil`
- Jupyter Notebook

## Dataset
- File: `smart_grid_dataset_full.csv`
- Contains hourly energy demand, availability, and cost for solar, wind, and hydro resources across multiple nodes.

**Sample Columns:**
- `Node`
- `Hour`
- `Demand_kW`
- `Solar_Availability_kW`
- `Wind_Availability_kW`
- `Hydro_Availability_kW`
- `Solar_Cost_USD_per_kWh`
- ...

## How to Run
1. Clone this repository or download the project.
2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn
   ```
3. Place `smart_grid_dataset_full.csv` in the project directory.
4. Open the notebook:
   ```bash
   jupyter notebook MLPCGROUPASSG.ipynb
   ```
5. Run all cells to execute the optimization and view results.

## Outputs
- Optimized energy allocation for each hour and node.
- Total energy cost and resource utilization.
- Performance metrics and execution time with/without parallelization.
- Graphs visualizing:
  - Demand vs availability.
  - GA convergence over generations.

## Parallelization
- The fitness evaluation step is parallelized using `multiprocessing.Pool`, leveraging all available CPU cores.
- Provides significant speedup for large population sizes.

## Future Improvements
- Introduce additional renewable sources.
- Extend GA with hybrid metaheuristics.
- Real-time optimization with streaming data.
- Deploy as a scalable API.
