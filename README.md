# Comparative Analysis of Machine Learning Algorithms for Heart Disease Prediction Using Clinical Data

## Project Overview

An independent research project investigating the effectiveness of traditional machine learning algorithms for heart disease classification using structured clinical data.

This study compares five classification algorithms through statistical analysis, systematic preprocessing, cross-validation, hyperparameter optimization, performance evaluation, and model interpretability.

## Research Objectives

- Investigate relationships between clinical predictors and heart disease status.
- Perform exploratory data analysis and statistical hypothesis testing.
- Implement and compare five machine learning algorithms.
- Optimize model hyperparameters using cross-validation.
- Evaluate classification performance on a separate test set.
- Investigate model interpretability and feature importance.
- Establish a locally reproducible experimental workflow.
- Identify research limitations and future research opportunities.

## Dataset

**UCI Heart Disease Dataset — Cleveland Subset**

- Total patient records: 303
- Clinical predictors: 13
- Classification type: Binary classification
- Records without heart disease: 164
- Records with heart disease: 139
- Training records: 242
- Testing records: 61

Dataset source: https://archive.ics.uci.edu/dataset/45/heart+disease

The raw dataset is excluded from this repository. Dataset acquisition information is provided in the data directory.

## Research Methodology

1. Dataset acquisition and exploration
2. Exploratory data analysis
3. Statistical hypothesis testing
4. Multiple hypothesis testing correction
5. Stratified train-test splitting
6. Missing value imputation
7. Feature scaling and categorical encoding
8. Machine learning pipeline development
9. Five-fold stratified cross-validation
10. Hyperparameter optimization using GridSearchCV
11. Test-set performance evaluation
12. Model interpretability
13. Model persistence and reproducibility verification

## Machine Learning Algorithms

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)

## Experimental Results

### Optimized Model Performance on the Test Set

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| SVM | 0.9180 | 0.8966 | 0.9286 | 0.9123 | 0.9600 |
| Logistic Regression | 0.8689 | 0.8125 | 0.9286 | 0.8667 | 0.9578 |
| KNN | 0.8852 | 0.8387 | 0.9286 | 0.8814 | 0.9578 |
| Random Forest | 0.8852 | 0.8621 | 0.8929 | 0.8772 | 0.9481 |
| Decision Tree | 0.8033 | 0.7667 | 0.8214 | 0.7931 | 0.8339 |

### Key Findings

- The optimized SVM achieved the highest observed test accuracy of 91.80%.
- The optimized SVM achieved a test ROC-AUC of 0.9600.
- Hyperparameter optimization improved cross-validation ROC-AUC for four of the five algorithms.
- Decision Tree demonstrated the largest improvement following hyperparameter optimization.
- Permutation feature importance identified the number of major vessels, chest pain type, thal, ST depression, and maximum heart rate as influential predictors within the optimized SVM.
- Local reproducibility checks reproduced the final model performance metrics.

The observed differences between models do not establish statistically significant superiority.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Joblib
- Jupyter Notebook
- Git and GitHub

## Repository Structure

| Path | Description |
|---|---|
| `data/` | Dataset documentation |
| `notebooks/` | Research notebook and experimental workflow |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Git exclusion rules |
| `README.md` | Project documentation |

The trained model is generated locally during notebook execution and is excluded from version control.

## Installation and Reproduction

### 1. Clone the repository

    git clone https://github.com/kcbibek088-us/heart-disease-prediction.git
    cd heart-disease-prediction

### 2. Create a Python virtual environment

The original experiments used Python 3.14.6.

    python3 -m venv .venv
    source .venv/bin/activate

### 3. Install dependencies

    python -m pip install -r requirements.txt

### 4. Obtain the dataset

Download the Cleveland dataset from the UCI Machine Learning Repository and place `processed.cleveland.data` inside the `data/` directory.

### 5. Launch Jupyter Notebook

    python -m notebook

Open `notebooks/heart_disease.ipynb` and execute the cells sequentially.

Some notebook paths may require adjustment depending on the local project directory.

Local reproducibility has been verified in the original development environment. Independent reproduction on another computer remains pending.

## Research Limitations

- Limited dataset size
- Historical clinical data
- Limited population diversity
- Absence of external validation
- Potential overfitting
- Limited clinical predictors
- Lack of probability calibration
- Exploratory analysis conducted before train-test splitting
- Uncertainty associated with a small test dataset
- Absence of prospective clinical validation

## Future Research Directions

- Larger and more diverse clinical datasets
- External model validation
- Advanced machine learning and deep learning algorithms
- Explainable AI techniques such as SHAP and LIME
- Nested cross-validation and statistical model comparisons
- Probability calibration
- Algorithmic fairness
- Multimodal healthcare artificial intelligence

## AI Assistance Disclosure

ChatGPT was used extensively as a technical tutor, coding assistant, debugging assistant, and research documentation assistant.

The experimental code was executed locally, and the reported performance metrics were obtained from actual notebook outputs.

Further independent study, code review, and methodological validation are ongoing.

## Project Status

- Experimental implementation: Completed
- Model evaluation: Completed
- Local reproducibility verification: Completed
- Repository documentation: In progress
- Independent technical revision: In progress
- Literature review: Pending
- Academic research report: Pending
- Research presentation: Pending

## Research Disclaimer

This project is intended exclusively for academic and educational research purposes.

The developed machine learning models are not clinically validated diagnostic tools and must not be used for medical diagnosis or clinical decision-making.

## Author

**Bibek K C**

B.S. in Computer Science — Texas State University  
Minor in Applied Mathematics

Research Interests: Artificial Intelligence, Machine Learning,
Computer Vision, Healthcare Technology, and Biomedical Data Analysis.