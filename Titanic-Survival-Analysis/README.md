# Titanic Survival Analysis

An end-to-end Data Analysis and Machine Learning project focused on exploring passenger survival patterns and predicting survival outcomes using the Titanic dataset.

## Project Overview

The objective of this project is to analyze the Titanic passenger dataset, identify factors associated with survival, and develop classification models to predict whether a passenger survived.

The project covers the complete data analysis workflow, from data inspection and cleaning to exploratory analysis, feature engineering, machine learning, and model evaluation.

## Objectives

- Analyze passenger demographics and survival patterns.
- Identify relationships between passenger characteristics and survival.
- Handle missing values and prepare data for modeling.
- Perform feature engineering and data preprocessing.
- Train and compare multiple classification models.
- Evaluate model performance using classification metrics.
- Investigate feature importance and classification thresholds.

## Tools & Technologies

- **Python** – Main programming language
- **Pandas & NumPy** – Data manipulation and analysis
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine learning and model evaluation
- **Jupyter Notebook** – Development environment

## Project Workflow

1. **Data Loading & Inspection** – Understanding dataset structure and variables.
2. **Data Cleaning** – Identifying missing values, duplicates, and data quality issues.
3. **Exploratory Data Analysis (EDA)** – Investigating survival patterns and relationships.
4. **Feature Engineering** – Creating features such as Title, FamilySize, IsAlone, Deck, and AgeGroup.
5. **Data Preprocessing** – Applying imputation, scaling, and one-hot encoding.
6. **Model Training** – Building Logistic Regression and Random Forest classifiers.
7. **Model Evaluation** – Comparing Accuracy, Precision, Recall, F1-Score, and ROC-AUC.
8. **Feature Importance** – Investigating the contribution of input features.
9. **Threshold Analysis** – Examining the impact of different classification thresholds.

## Model Performance

The final Logistic Regression model with median imputation achieved the best overall performance among the evaluated models.

| Metric | Score |
|---|---:|
| Accuracy | 84.36% |
| Precision | 82.54% |
| Recall | 75.36% |
| F1-Score | 78.79% |
| ROC-AUC | 87.01% |

### Model Comparison

| Model | Accuracy | F1-Score | ROC-AUC |
|---|---:|---:|---:|
| Logistic Regression (Median) | 84.36% | 78.79% | 87.01% |
| Logistic Regression (KNN) | 83.24% | 77.61% | 86.47% |
| Random Forest | 81.56% | 74.42% | 85.39% |
| Optimized Random Forest (Pipeline) | 80.45% | 72.87% | 84.84% |

## Key Findings

- Female passengers had a substantially higher survival rate than male passengers.
- First-class passengers had higher survival rates than third-class passengers.
- Family size was associated with survival outcomes.
- Passenger age and ticket fare showed different patterns across survival groups.
- Title and Sex were the most influential features in the final model's permutation importance analysis.

## Important Notes

- The dataset contains missing values, particularly in Age and Cabin.
- Feature associations do not necessarily imply causal relationships.
- The final model was evaluated on a held-out test set.
- Model performance reflects this dataset and the selected experimental setup; it should not be interpreted as a guarantee of real-world predictive performance.

## Project Files

- `Titanic_Survival_Analysis.ipynb` – Complete notebook with code, analysis, visualizations, and model evaluation.
- `Titanic_Survival_Analysis.html` – Exported HTML version of the notebook.

## Conclusion

This project demonstrates an end-to-end approach to data analysis and predictive modeling, combining data preparation, exploratory analysis, feature engineering, model comparison, and performance interpretation.

The results highlight the importance of data quality, appropriate preprocessing, model evaluation, and clear communication of analytical findings.
