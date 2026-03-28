# 🚢 Titanic Survival Prediction

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Machine Learning](https://img.shields.io/badge/ML-Classification-green.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)

## 📌 Project Overview

This project predicts passenger survival on the Titanic using machine learning algorithms. Built as part of the famous Kaggle competition, it demonstrates data preprocessing, exploratory data analysis, feature engineering, and model evaluation.

---

## 🎯 Objective

Predict whether a passenger survived the Titanic disaster based on features like:
- Passenger class
- Age
- Gender
- Number of siblings/spouses aboard
- Number of parents/children aboard
- Fare
- Embarkation port

---

## 📊 Dataset

**Source:** [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic)

**Files:**
- `train.csv` - Training dataset (891 passengers)
- `test.csv` - Test dataset (418 passengers)

**Target Variable:** `Survived` (0 = No, 1 = Yes)

---

## 🛠️ Technologies Used

- **Python 3.8+**
- **Libraries:**
  - `pandas` - Data manipulation
  - `numpy` - Numerical operations
  - `matplotlib` & `seaborn` - Data visualization
  - `scikit-learn` - Machine learning models
  - `jupyter` - Interactive notebook

---

## 🔍 Methodology

### 1. **Data Preprocessing**
- Handled missing values (Age, Cabin, Embarked)
- Removed irrelevant features (Name, Ticket)
- Encoded categorical variables (Sex, Embarked)

### 2. **Exploratory Data Analysis (EDA)**
- Survival rate analysis by gender, class, age
- Correlation heatmaps
- Distribution plots

### 3. **Feature Engineering**
- Created family size feature
- Binned age into categories
- Extracted titles from names

### 4. **Model Training**
Tested multiple algorithms:
- Logistic Regression
- Random Forest Classifier
- Decision Tree
- Support Vector Machine (SVM)
- Gradient Boosting

### 5. **Model Evaluation**
- Accuracy Score
- Confusion Matrix
- Precision, Recall, F1-Score
- Cross-validation

---

## 📈 Results

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| Logistic Regression | 79.8% | 0.78 | 0.74 | 0.76 |
| Random Forest | **83.2%** | **0.82** | **0.80** | **0.81** |
| Decision Tree | 77.5% | 0.75 | 0.73 | 0.74 |
| SVM | 81.1% | 0.80 | 0.77 | 0.78 |
| Gradient Boosting | 82.5% | 0.81 | 0.79 | 0.80 |

**Best Model:** Random Forest Classifier with 83.2% accuracy

---

## 🚀 How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/titanic-survival-prediction.git
cd titanic-survival-prediction
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Notebook
```bash
jupyter notebook notebooks/titanic_analysis.ipynb
```

### 4. Train the Model
```bash
python src/model_training.py
```

### 5. Make Predictions
```bash
python src/prediction.py
```

---

## 📁 Project Structure
```
titanic-survival-prediction/
│
├── data/                   # Dataset files
├── notebooks/              # Jupyter notebooks
├── src/                    # Python scripts
│   ├── data_preprocessing.py
│   ├── model_training.py
│   └── prediction.py
├── models/                 # Trained models
├── results/                # Visualizations and metrics
├── requirements.txt        # Dependencies
├── README.md              # Project documentation
└── .gitignore             # Git ignore file
```

---

## 📸 Visualizations

### Survival Rate by Gender
![Gender Survival](results/visualizations/gender_survival.png)

### Age Distribution
![Age Distribution](results/visualizations/age_distribution.png)

### Correlation Heatmap
![Correlation](results/visualizations/correlation_heatmap.png)

---

## 🔑 Key Insights

1. **Gender** was the strongest predictor - females had 74% survival rate vs 19% for males
2. **Passenger Class** significantly impacted survival - 1st class had 63% survival
3. **Age** mattered - children under 10 had higher survival rates
4. **Family Size** - passengers with 1-3 family members had better survival odds

---

## 🎓 Lessons Learned

- Importance of feature engineering in improving model performance
- Handling missing data strategically impacts accuracy
- Ensemble methods (Random Forest) often outperform single algorithms
- Cross-validation is crucial to avoid overfitting

---

## 🔮 Future Improvements

- [ ] Implement deep learning models (Neural Networks)
- [ ] Hyperparameter tuning using GridSearchCV
- [ ] Feature selection using RFE
- [ ] Deploy model as web app using Flask/Streamlit
- [ ] Try ensemble techniques (Stacking, Voting)

---

## 👨‍💻 Author

**Your Name**
- GitHub: [@Jishnujeevan79](https://github.com/@Jishnujeevan79)
- LinkedIn: [Your Profile](www.linkedin.com/in/jishnu--tippineni-)
- Email: jishnujeevantippineni@gmail.com
---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgments

- [Kaggle](https://www.kaggle.com/c/titanic) for the dataset
- Scikit-learn documentation
- Machine learning community

---

## 🌟 Give a Star!

If you found this project helpful, please give it a ⭐️!
