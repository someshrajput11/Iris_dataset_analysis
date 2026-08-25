# Iris Dataset Analysis

Exploratory data analysis of the classic Iris dataset using Python and Pandas.

## What this project covers
- Loading and previewing the dataset
- Checking structure: shape, column names, and data types
- Identifying missing values
- Exploring unique values and class distribution (`Species`)
- Basic statistical analysis (mean, median, standard deviation, `describe()`)
- Light data cleaning (dropping the non-informative `Id` column)

## Dataset
`Iris.csv` — 150 rows, 6 columns (`Id`, `SepalLengthCm`, `SepalWidthCm`, `PetalLengthCm`, `PetalWidthCm`, `Species`). No missing values. Three balanced classes: *Iris-setosa*, *Iris-versicolor*, *Iris-virginica* (50 each).

## Tech stack
Python, Pandas

## How to run
```bash
pip install pandas jupyter
jupyter notebook iris_analysis.ipynb
```

## Files
- `iris_analysis.ipynb` — full analysis notebook with outputs
- `Iris.csv` — dataset
