# Student Score Prediction Using Machine Learning

A machine learning project that predicts students' examination scores based on academic and lifestyle-related factors using **Linear Regression**.

## Project Overview

Student performance can be influenced by several factors, including study hours, attendance, previous academic performance, sleep, tutoring, and physical activity.

This project explores these factors and develops a machine learning model to estimate students' exam scores.

The project follows a complete machine learning workflow, including data exploration, data cleaning, feature selection, model training, evaluation, and prediction.

## Objectives

- Explore and understand student performance data.
- Clean and preprocess the dataset.
- Analyze relationships between student factors and exam scores.
- Identify useful numerical features.
- Build a Linear Regression prediction model.
- Evaluate model performance using regression metrics.
- Save the trained model for future predictions.

## Dataset

**Dataset:** Student Performance Factors

- Total records: 6,607 students
- Total columns: 20
- Input features: 19
- Target variable: `Exam_Score`

The dataset includes academic, family, school, and lifestyle-related information.

### Features used in the final model

| Feature | Description |
|---|---|
| Hours_Studied | Number of hours spent studying |
| Attendance | Student attendance percentage |
| Sleep_Hours | Average sleep hours |
| Previous_Scores | Previous academic scores |
| Tutoring_Sessions | Number of tutoring sessions |
| Physical_Activity | Physical activity level |

**Target variable:** `Exam_Score`

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow

1. **Data Loading:** Import the dataset using Pandas.
2. **Data Understanding:** Examine dataset structure, data types, descriptive statistics, and missing values.
3. **Data Cleaning:** Handle missing categorical values using mode imputation and check for duplicates.
4. **Exploratory Data Analysis:** Visualize distributions, relationships, and correlations.
5. **Feature Selection:** Select numerical features for model training.
6. **Train-Test Split:** Divide the dataset into 80% training and 20% testing data.
7. **Model Training:** Train a Linear Regression model.
8. **Model Evaluation:** Evaluate performance using MAE, MSE, RMSE, and R².
9. **Model Comparison:** Compare the baseline model with the expanded model.
10. **Prediction:** Test the trained model using a new student record.
11. **Model Saving:** Save the trained model using Joblib.

## Model Performance

Two Linear Regression models were developed.

- **Baseline model:** Uses Attendance and Hours_Studied.
- **Expanded model:** Uses six numerical input features.

### Evaluation results

| Metric | Baseline Model | Expanded Model |
|---|---:|---:|
| MAE | 1.4690 | 1.2659 |
| RMSE | 2.4102 | 2.2507 |
| R² Score | 0.5890 | 0.6416 |

### Best Model

The expanded Linear Regression model achieved better results across all three evaluation metrics.

- Mean Absolute Error (MAE): **1.2659**
- Root Mean Squared Error (RMSE): **2.2507**
- R² Score: **0.6416**

The model explains approximately 64.16% of the variation in exam scores on the test dataset.

## Visualizations

The project includes the following visualizations:

| Visualization | Description |
|---|---|
| Study Hours Distribution | Distribution of student study hours |
| Exam Score Distribution | Distribution of examination scores |
| Study Hours vs Exam Score | Relationship between study time and exam performance |
| Correlation Heatmap | Correlations among numerical features |
| Sleep and Attendance Analysis | Relationships between sleep, attendance, and exam scores |
| Actual vs Predicted | Comparison of actual and predicted scores |
| Residual Distribution | Distribution of prediction errors |

All visualization images are stored in the `visualizations/` directory.

## Sample Prediction

A new student record was used to test the trained model.

| Feature | Value |
|---|---:|
| Hours_Studied | 25 |
| Attendance | 90 |
| Sleep_Hours | 8 |
| Previous_Scores | 80 |
| Tutoring_Sessions | 2 |
| Physical_Activity | 3 |

**Predicted Exam Score: 71.15**

This demonstrates that the saved model can estimate exam scores for new student records. Predictions are estimates, not guaranteed results.

## Project Structure

```text
student_score_prediction/
│
├── dataset/
│   └── StudentPerformanceFactors.csv
│
├── notebooks/
│   └── student_score_prediction.ipynb
│
├── models/
│   └── student_score_prediction_model.pkl
│
├── visualizations/
│   ├── 01_study_hours_distribution.png
│   ├── 02_exam_score_distribution.png
│   ├── 03_study_hours_vs_exam_score.png
│   ├── 04_correlation_heatmap.png
│   ├── 05_sleep_and_attendance_analysis.png
│   ├── 06_actual_vs_predicted.png
│   └── 07_residual_distribution.png
│
└── README.md
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd student_score_prediction
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

Open:

```text
notebooks/student_score_prediction.ipynb
```

Run the notebook cells sequentially to reproduce the analysis and model training.

## Limitations and Future Improvements

### Current limitations

- The current model uses only six numerical features; categorical features are not included.
- The model uses a single train-test split for evaluation.
- The dataset contains one exam score above 100, which was retained because its validity could not be independently verified.
- Model predictions should not be treated as guaranteed examination results.

### Future improvements

- Apply categorical feature encoding.
- Experiment with Random Forest and other regression algorithms.
- Perform cross-validation and hyperparameter tuning.
- Compare multiple models to identify the best-performing approach.
- Develop a simple web application for interactive student score prediction.
- Improve model interpretability and prediction reliability.

## Author

**Cherinet Asrat**

Computer Science Graduate | Full-Stack MERN Developer | AI & Data Science Trainee

- GitHub: [Your GitHub Profile](https://github.com/cheruu23)
- LinkedIn: [Cherinet Asrat](https://www.linkedin.com/in/cherinet-asrat-697953410/)

## Acknowledgment

This project was developed as a practical machine learning exercise to strengthen skills in Python, data analysis, visualization, and predictive modeling.

---

**Project Status:** Completed — Initial Machine Learning Model
