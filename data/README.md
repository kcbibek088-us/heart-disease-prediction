# Dataset Documentation

## Source

UCI Machine Learning Repository
Heart Disease Dataset (Cleveland subset)

https://archive.ics.uci.edu/dataset/45/heart+disease

## Dataset Characteristics

- Patient records: 303
- Input features: 13
- Original target variable: num
- Missing values: 6
- Duplicate rows: 0
- Complete records: 297

## Download Instructions

From the project root directory, run:

curl -fL "https://archive.ics.uci.edu/ml/machine-learning-databases/heart-disease/processed.cleveland.data" -o data/processed.cleveland.data

## Data Processing

The original dataset is preserved without modification.
Missing values are represented by question marks.
The original target is converted to binary classification
within the research notebook.

## Limitations

The dataset is small and historical.
This project is intended for educational research,
not clinical diagnosis.
