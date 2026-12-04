# Heart Disease Prediction | Machine Learning

A machine learning project that predicts the presence or absence of **heart disease** based on clinical and cardiovascular health characteristics.

The project focuses on building a structured classification workflow, from initial data inspection and validation to preprocessing, model evaluation, and prediction submission.

## 🎯 Project Overview

The objective is to develop a binary classification model capable of predicting whether an individual has heart disease based on medical measurements and clinical indicators.

**Target variable:** `Heart Disease`

- `0` - Absence
- `1` - Presence

**Dataset:**

- Training samples: 630,000
- Test samples: 270,000
- Input features: 13

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## ⚙️ Project Workflow

### 1. Data Loading & Validation

- Loaded training and testing datasets.
- Inspected dataset dimensions and feature distributions.
- Validated column alignment between training and testing datasets.
- Checked for missing values and duplicate records.
- Inspected numerical distributions and potential outliers.
- Generated boxplots for numerical feature analysis.

### 2. Data Preprocessing

- Target encoding: Label Encoding applied to the `Heart Disease` column.
- Outlier analysis: Inspected potential outliers using the IQR method.
- Outlier treatment: Retained observations after evaluating their clinical plausibility.
- Feature preprocessing: No numerical scaling required for Random Forest.

**Important:** Potential outliers were retained because extreme clinical measurements can represent valid patient conditions rather than data-entry errors.

### 3. Cross-Validation

Implemented **5-Fold Stratified Cross-Validation** to evaluate model performance while maintaining class proportions across folds.

Evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-score

Weighted evaluation metrics were used to account for potential class imbalance.

### 4. Model Training & Evaluation

Used **Random Forest Classifier** with GridSearchCV.

The evaluated configuration included:

- `n_estimators`: 500
- `max_depth`: 10
- `min_samples_split`: 5
- `min_samples_leaf`: 1
- `max_features`: `sqrt`

Model evaluation was performed using 5-Fold Stratified Cross-Validation, with weighted F1-score as the primary selection metric.

### 5. Prediction & Submission

- Generated predictions on 270,000 unseen test samples.
- Preserved the original target encoding.
- Created the final submission DataFrame.
- Validated submission dimensions and column names.
- Checked for missing values and duplicate IDs.
- Exported the final predictions to CSV.

## 📊 Model Performance

**5-Fold Cross-Validation Results:**

| Metric | Score |
|---|---:|
| Accuracy | 0.8851 |
| Precision | 0.8850 |
| Recall | 0.8851 |
| Weighted F1-score | 0.8850 |

**Best evaluated parameters:**

```python
{
    'n_estimators': 500,
    'max_depth': 10,
    'min_samples_split': 5,
    'min_samples_leaf': 1,
    'max_features': 'sqrt'
}
```

## 📁 Project Structure

```text
heart-disease-prediction/
│
├── heart_disease_prediction.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

Dataset files and generated submissions can be excluded from the repository using `.gitignore`.

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/harutyun0avanesyan/heart_disease_prediction
cd heart-disease-prediction
```

### 2. Install dependencies

Make sure Python is installed, then run:

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

Download the dataset from its original source.

Place the following files in the project root directory:

```text
train.csv
test.csv
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `heart_disease_prediction.ipynb` and run all cells.

The notebook will generate `submission.csv` containing the final predictions.

## 💡 Key Takeaways

This project provided practical experience with:

- Exploratory Data Analysis (EDA).
- Data validation and quality inspection.
- Clinical feature distribution analysis.
- Outlier detection using the IQR method.
- Target encoding with LabelEncoder.
- Stratified Cross-Validation.
- Random Forest classification.
- Model evaluation using multiple classification metrics.
- Prediction generation and submission validation.

---

**Author:** Harutyun Avanesyan

**Project Type:** Supervised Machine Learning | Binary Classification
