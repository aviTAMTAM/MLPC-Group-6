# Smart Grid Optimization with a Genetic Algorithm

Group coursework project. We used a genetic algorithm (GA) to split hourly energy demand across solar, wind and hydro sources for 10 grid nodes over 24 hours. We ran the GA serially and in parallel, and compared both with a simple greedy method.

## Dataset

`MLPC group/Dataset/smart_grid_dataset_full.csv`: 240 rows (10 nodes x 24 hours) with demand, source availability, cost per kWh, distance and loss factor.

## Method

- **Chromosome:** each node's share of solar, wind and hydro
- **Fitness:** energy cost + losses + a penalty for exceeding a source's availability (lower is better)
- **Operators:** tournament selection, blend crossover, random mutation
- **Settings:** population 30, 50 generations, mutation rate 0.1
- **Parallel version:** fitness evaluation through `multiprocessing.Pool`
- **Baseline:** greedy allocation that uses solar first, then wind, then hydro

## Results

Averages over the 24 hours:

| Method | Average fitness (lower is better) | Average runtime |
|---|---|---|
| Serial GA | 167,020 | 2.60 s |
| Parallel GA | 167,020 | 5.71 s |
| Greedy baseline | **166,677** | not measured |

## What we learned

- **Parallel was slower.** It took about 2.2 times as long as the serial version. Each fitness evaluation is very cheap, and the code creates a new process pool every generation, so the overhead most likely outweighs the gain.
- **Greedy scored slightly better** (about 0.2%) in every hour. In this dataset total demand is higher than total supply in every hour, so the shortage penalty makes up most of the score and leaves the GA little to optimise.

## Limitations

- The greedy runtime shown in the notebook is a placeholder (half the parallel GA's time), not a measurement.
- Availability, cost and loss factors are averaged across nodes, and distance is not used.

## Possible improvements

- Reuse one process pool, and test with larger populations
- Time the greedy method properly
- Test on data where supply can meet demand

## How to run

1. `pip install numpy pandas matplotlib seaborn psutil jupyter`
2. Open `MLPC group/MLPCGROUPASSG.ipynb`
3. Change the path in the "Load Dataset" cell to `Dataset/smart_grid_dataset_full.csv` (it currently points to a Google Colab path)
4. Run all cells
