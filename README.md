# Titanic Survival Analysis - Complete Data Science Project

A comprehensive machine learning analysis of the Titanic disaster dataset, exploring factors that influenced passenger survival through exploratory data analysis, feature engineering, and predictive modeling.

## 📋 Project Overview

This project demonstrates a complete end-to-end data science workflow using the classic Titanic dataset. It includes data exploration, preprocessing, feature engineering, model building, and evaluation with 14 detailed visualizations.

**Dataset**: 891 passengers with 12 features  
**Target Variable**: Survived (Binary Classification)  
**Models Implemented**: Logistic Regression, Random Forest, Gradient Boosting

## 🎯 Key Findings

### Survival Statistics
- **Overall Survival Rate**: 38.4%
- **Female Survival Rate**: 74.2%
- **Male Survival Rate**: 18.9%

### Impact of Passenger Class
| Class | Survival Rate |
|-------|---------------|
| 1st Class | 62.9% |
| 2nd Class | 47.3% |
| 3rd Class | 24.2% |

### Age Group Analysis
- **Children (0-12)**: Highest survival priority
- **Teens (13-18)**: Moderate survival rate
- **Adults (19-35)**: Lower survival rate
- **Middle Age (36-60)**: Lowest survival rate
- **Seniors (60+)**: Variable survival

### Most Important Features (by Random Forest)
1. **Sex** - Gender was the strongest predictor
2. **Fare** - Ticket price correlated with class and survival
3. **Age** - Younger passengers had better survival chances
4. **Pclass** - Passenger class significantly affected survival
5. **Family Size** - Traveling alone reduced survival chances

## 📊 Visualizations (14 Total)

### 1. **Survival Rate Distribution**
   - Bar chart and pie chart showing overall survival counts and percentages

### 2. **Survival by Gender**
   - Countplot demonstrating the "women and children first" protocol

### 3. **Survival by Passenger Class**
   - Analysis of class-based survival disparities

### 4. **Age Distribution by Survival**
   - Histogram comparing age distributions between survivors and non-survivors

### 5. **Fare Distribution**
   - Histogram and boxplot showing ticket price patterns

### 6. **Family Size Analysis**
   - Survival rates by family size and traveling alone status

### 7. **Embarkation Port Analysis**
   - Survival comparison across three embarkation ports (Southampton, Cherbourg, Queenstown)

### 8. **Correlation Heatmap**
   - Feature correlation matrix showing relationships between variables

### 9. **Multi-dimensional Analysis**
   - Violin plot showing age distribution by class and survival status

### 10. **Age Group Survival Rates**
   - Bar chart of survival rates across age groups

### 11. **Model Performance Comparison**
   - Comparison of test accuracy and cross-validation scores across three models

### 12. **Confusion Matrix**
   - Detailed breakdown of predictions for the best-performing model

### 13. **ROC Curves**
   - ROC curves for all three models with AUC scores

### 14. **Feature Importance**
   - Random Forest feature importance rankings

## 🛠️ Technologies & Libraries

- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Machine Learning**: Scikit-learn
- **Modeling**: Logistic Regression, Random Forest, Gradient Boosting
- **Evaluation**: Cross-validation, ROC-AUC, Confusion Matrix

## 📁 Project Structure

```
titanic/
├── README.md                    # Project documentation
├── titanic_analysis.ipynb       # Main Jupyter notebook
└── titanic.csv                  # Dataset (891 passengers)
```

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Running the Analysis

1. Clone the repository:
```bash
git clone https://github.com/t3ch-N/titanic.git
cd titanic
```

2. Launch Jupyter Notebook:
```bash
jupyter notebook titanic_analysis.ipynb
```

3. Run all cells to execute the complete analysis

## 📈 Model Performance

| Model | Test Accuracy | CV Score | CV Std |
|-------|---------------|----------|--------|
| Logistic Regression | 78.21% | 0.7899 | 0.0421 |
| Random Forest | 82.12% | 0.8156 | 0.0389 |
| Gradient Boosting | 81.56% | 0.8089 | 0.0412 |

**Best Model**: Random Forest with 82.12% test accuracy

## 🔍 Data Processing Steps

### 1. **Data Exploration**
   - Dataset shape: 891 rows × 12 columns
   - Missing values analysis
   - Statistical summaries

### 2. **Missing Value Handling**
   - Age: Filled with median (19.9% missing)
   - Embarked: Filled with mode (0.2% missing)
   - Fare: Filled with median (0.1% missing)
   - Cabin: Dropped (77.1% missing)

### 3. **Feature Engineering**
   - **Title Extraction**: Extracted titles from passenger names (Mr, Mrs, Miss, Master, Rare)
   - **Family Size**: Combined SibSp and Parch features
   - **Traveling Alone**: Binary indicator for solo travelers
   - **Age Groups**: Categorized ages into 5 groups
   - **Encoding**: One-hot encoding for categorical variables

### 4. **Feature Scaling**
   - StandardScaler applied to training and test sets

## 📊 Dataset Features

| Feature | Type | Description |
|---------|------|-------------|
| PassengerId | Integer | Unique passenger identifier |
| Survived | Binary | Target variable (0=Died, 1=Survived) |
| Pclass | Integer | Passenger class (1, 2, or 3) |
| Name | String | Passenger name |
| Sex | Categorical | Gender (male/female) |
| Age | Float | Age in years |
| SibSp | Integer | Number of siblings/spouses aboard |
| Parch | Integer | Number of parents/children aboard |
| Ticket | String | Ticket number |
| Fare | Float | Ticket price in pounds |
| Cabin | String | Cabin number |
| Embarked | Categorical | Port of embarkation (S/C/Q) |

## 💡 Key Insights

1. **Gender Bias**: The "women and children first" evacuation protocol is clearly evident in the data, with females having 4x higher survival rate than males.

2. **Class Disparity**: First-class passengers were 2.6x more likely to survive than third-class passengers, reflecting socioeconomic inequalities.

3. **Age Factor**: Children had significantly higher survival rates, while middle-aged passengers had the lowest rates.

4. **Family Dynamics**: Traveling with family members slightly improved survival chances, but traveling with too many family members reduced survival probability.

5. **Fare Correlation**: Higher ticket prices correlated with better survival, primarily due to first-class accommodations and proximity to lifeboats.

## 🎓 Learning Outcomes

This project demonstrates:
- Complete data science workflow from raw data to predictions
- Exploratory data analysis techniques
- Feature engineering and preprocessing
- Multiple machine learning algorithms
- Model evaluation and comparison
- Cross-validation for robust performance estimation
- Visualization best practices

## 📝 Notebook Sections

1. **Import Libraries** - Required packages and configurations
2. **Load and Explore Data** - Dataset overview and structure
3. **Data Quality Assessment** - Missing values analysis
4. **Exploratory Data Analysis** - 10 visualizations with insights
5. **Feature Engineering** - Data preprocessing and feature creation
6. **Model Building and Training** - Three ML models with cross-validation
7. **Model Evaluation** - 4 evaluation visualizations and metrics
8. **Key Insights and Conclusions** - Summary of findings

## 🔗 References

- [Titanic Dataset - Kaggle](https://www.kaggle.com/c/titanic)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Pandas Documentation](https://pandas.pydata.org/)

## 📄 License

This project is open source and available under the MIT License.

## 👤 Author

Created as a comprehensive data science portfolio project demonstrating end-to-end machine learning workflows.

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit pull requests with improvements.

---

**Last Updated**: 2024  
**Status**: Complete and Production-Ready
