# Water Quality Prediction and Analysis Using Machine Learning

<p align="center"><img src="images/Water_quality_image.avif")</p>
  
## Project Overview

Water is one of the most essential resources for human survival. Access to clean and safe drinking water is important for maintaining public health and preventing waterborne diseases. However, water quality can be affected by various physical and chemical properties, making it important to regularly assess whether water is suitable for drinking.

**Water Quality Prediction and Analysis** is a machine learning-based classification project that aims to predict whether a water sample is potable (suitable for drinking) or non-potable (not suitable for drinking) based on its water quality measurements.

The project uses a water potability dataset containing different water quality parameters. Exploratory Data Analysis (EDA), data preprocessing, visualization and multiple machine learning classification algorithms are applied to analyze the dataset and predict water potability.

The main objective is to develop a predictive model that can support preliminary water quality assessment through data-driven analysis.

## Project Objectives

- Analyze water quality data using exploratory data analysis.
- Identify and handle missing values in the dataset.
- Understand the distribution and relationships between water quality parameters.
- Detect potential outliers using statistical visualization techniques.
- Apply different machine learning classification algorithms.
- Compare model performance using appropriate evaluation metrics.
- Identify important water quality features influencing model predictions.
- Predict whether a new water sample is potable or non-potable.

## Dataset Description

The project uses a water potability dataset containing 3,276 observations and nine input features, along with one target variable.

### Input Features

1. **pH:** Indicates the acidity or alkalinity of water.
2. **Hardness:** Represents the concentration of calcium and magnesium salts.
3. **Solids:** Represents the total dissolved solids in water.
4. **Chloramines:** Measures the amount of chloramines present in water.
5. **Sulfate:** Represents the sulfate concentration.
6. **Conductivity:** Measures the ability of water to conduct electricity.
7. **Organic Carbon:** Indicates the amount of organic carbon present.
8. **Trihalomethanes:** Represents the concentration of trihalomethanes.
9. **Turbidity:** Measures the clarity or cloudiness of water.

### Target Variable

**Potability**

- 0 – Non-Potable Water
- 1 – Potable Water

## Project Workflow

The project follows these major steps:

1. Dataset Loading
2. Exploratory Data Analysis
3. Missing Value Analysis
4. Data Visualization
5. Outlier Detection
6. Data Preprocessing
7. Train-Test Splitting
8. Machine Learning Model Training
9. Model Evaluation and Comparison
10. Feature Importance Analysis
11. Sample Water Potability Prediction
12. Final Model Selection

## Dataset Loading
![Dataset preview](images/Dataset_Loading_Water.png)

## Data Preprocessing

The dataset contains missing values in three input features:

- pH
- Sulfate
- Trihalomethanes

Median imputation is used to handle the missing values. The imputer is fitted using only the training data to prevent data leakage.

The dataset is divided into training and testing sets using an 80:20 split with stratification to preserve the class distribution.

## Data Visualization

The following visualizations are performed:

- **Class Distribution:** Examines the distribution of potable and non-potable samples.
  ![Potability Distribution](images/Barchart_Water.png)

- **Histograms:** Understands the distribution of water quality parameters.
  ![Feature Histograms](images/Histogram_Water.png)
  
- **Correlation Heatmap:** Identifies relationships between numerical features.
  ![Correlation Heatmap](images/Correlation_Water.png)

## Machine Learning Algorithms

Seven supervised classification algorithms are implemented and compared:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. K-Nearest Neighbors (KNN)
5. Support Vector Machine (SVM)
6. Gaussian Naive Bayes
7. XGBoost Classifier

## Model Evaluation

The models are evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Macro F1-score
- Confusion Matrix

These metrics help compare the performance of the classification algorithms and understand how effectively they identify potable and non-potable water samples.

## Model Comparison Results

The following results were obtained during model evaluation:

| Model | Accuracy | Precision | Recall | F1-score | Macro F1 |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 52.4% | 41.5% | 53.1% | 46.6% | 51.9% |
| Decision Tree | 59.5% | 48.0% | 46.1% | 47.0% | 57.1% |
| Random Forest | 64.9% | 56.9% | 41.8% | 48.2% | 60.9% |
| KNN | 61.4% | 50.9% | 32.0% | 39.3% | 55.5% |
| SVM | 62.2% | 51.6% | 50.8% | 51.2% | 60.2% |
| Naive Bayes | 61.4% | 51.6% | 18.8% | 27.5% | 50.6% |
| XGBoost | 64.8% | 59.1% | 31.6% | 41.2% | 58.0% |

![Model Comparison](images/model_comparision.png)

## Feature Importance

Random Forest feature importance is used to understand which water quality parameters contribute most to the model's predictions.

The five highest-ranked features in the current model are:

1. pH – 0.1311
2. Sulfate – 0.1250
3. Hardness – 0.1202
4. Chloramines – 0.1162
5. Solids – 0.1132

![Feature Importance](images/Feature_Importance_Water.png)

Feature importance represents the model's relative reliance on features and does not establish a causal relationship with water potability.

## Final Model Selection

Based on the evaluated results, **Random Forest** was selected as the best overall model because it achieved the highest accuracy of 64.9% and Macro F1-score of 60.9%.

SVM achieved the highest positive-class recall of 50.8% and positive-class F1-score of 51.2%, while XGBoost achieved the highest positive-class precision of 59.1%.

Therefore, Random Forest was selected based on its overall performance, while the other models provided useful comparisons.

## Technologies Used

- **Python:** Main programming language.
- **Jupyter Notebook:** Development environment.
- **NumPy:** Numerical computations.
- **Pandas:** Data manipulation and analysis.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **Scikit-learn:** Data preprocessing, classification and model evaluation.
- **XGBoost:** Gradient boosting classification.

## Future Scope

The project can be further improved by:

- Integrating IoT sensors for real-time water quality monitoring.
- Collecting larger datasets from different geographical locations.
- Applying hyperparameter tuning and advanced machine learning techniques.
- Including additional chemical, physical and biological water quality parameters.
- Developing a web or mobile application for user-friendly predictions.
- Extending the system to support water treatment and environmental monitoring activities.

## Limitations

- The dataset contains missing values in some features.
- The model provides moderate classification performance.
- The dataset contains more non-potable samples than potable samples.
- The model uses a limited number of water quality parameters.
- Predictions may not generalize to all geographical locations or water sources.

**Disclaimer:** This project is intended for educational purposes and preliminary water quality screening. Machine learning predictions cannot certify drinking water safety or replace laboratory testing and applicable drinking water standards.

## Conclusion

This project demonstrates how machine learning classification techniques can be used to analyze water quality measurements and predict water potability. Seven classification algorithms were implemented and compared, with Random Forest achieving the best overall performance in the current evaluation.

The project provides a foundation for further development of intelligent water quality monitoring and prediction systems.
