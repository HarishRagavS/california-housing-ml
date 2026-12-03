# california-housing-ml
ITCS 3156 final project. This project predicts the median house value of California census block groups and compares two machine learning models: linear regression (baseline) and a random forest.

## Files
- `housing.ipynb`: the full pipeline: data exploration, preprocessing, both models, results, and analysis.

## Data
California Housing dataset (1990 U.S. census), loaded directly from scikit-learn, so no download is needed. 20,640 rows and 8 features; the target is the median house value in units of $100,000. 20,509 rows remain after removing 131 outliers

## Dataset

California Housing (1990 U.S. census), loaded with sklearn.datasets.fetch_california_housing(as_frame=True). It downloads automatically when you run the notebook. Documentation: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html

## Results
| Model | RMSE | R² |
| --- | --- | --- |
| Linear Regression | 0.680 | 0.654 |
| Random Forest | 0.505 | 0.809 |

## How to run
1. Install the requirements: `pip install numpy pandas matplotlib seaborn scikit-learn jupyter`
2. Open `housing.ipynb` in Jupyter and run all cells.

## Author
Harish Ragav Saravanan, UNC Charlotte
