# Flood Probability Prediction

Individual coursework project. It predicts flood probability from 18 environmental and infrastructure factors, and compares Linear Regression with Random Forest in both scikit-learn and PySpark.

## Data

- `train_flood.csv`, 1,117,957 rows. The file is not included in this repository.
- 18 input features, such as monsoon intensity, drainage, deforestation, urbanization and dam quality
- Target: `FloodProbability`

## Method

1. Dropped the ID, engineered statistics and other unused columns
2. Checked for missing values (none in the columns used)
3. Removed rows with outliers using the IQR rule, leaving 667,079 rows
4. Explored the data with box plots, a histogram and a correlation heatmap
5. Trained on 80% of the data and tested on 20%

## Results

| Model | Library | R² | MAE | RMSE |
|---|---|---|---|---|
| **Linear Regression** | scikit-learn | **0.716** | 0.0209 | 0.0260 |
| **Linear Regression** | PySpark | **0.716** | 0.0209 | 0.0260 |
| Random Forest (100 trees) | scikit-learn | 0.598 | 0.0253 | 0.0310 |
| Random Forest (100 trees) | PySpark | 0.205 | 0.0352 | 0.0436 |

## What I learned

- **The simpler model won.** Linear Regression beat Random Forest, which suggests the relationship is mostly linear.
- **Library defaults matter.** PySpark limits trees to a depth of 5 by default, while scikit-learn lets them grow fully. That likely explains most of the gap between the two Random Forests.

## Limitations

- The outlier step removed about 40% of the rows, and the test set was also taken from the filtered data. Scores on unfiltered data may differ.
- The models were not tuned or cross-validated.

## How to run

1. `pip install pandas numpy matplotlib seaborn scikit-learn pyspark jupyter`
2. Open `MLPC indi/Flood prediction.ipynb`
3. Change the CSV path to your own copy of the data (it currently points to Google Drive)
4. Run all cells
