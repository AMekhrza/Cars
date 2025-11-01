# Electric Vehicle Population Data Analysis

A comprehensive data science project analyzing electric vehicle population data using machine learning techniques to predict Clean Alternative Fuel Vehicle (CAFV) eligibility.

## 📋 Overview

This project performs exploratory data analysis (EDA) and builds machine learning models to analyze and predict patterns in electric vehicle data. The analysis includes data preprocessing, feature engineering, dimensionality reduction, and model comparison using multiple classification algorithms.

## 📊 Dataset

The project uses the **Electric Vehicle Population Data** dataset (`Electric_Vehicle_Population_Data (2).csv`), which contains information about electric vehicles including:

- Vehicle Identification Number (VIN)
- Location data (County, City, State, Postal Code)
- Vehicle details (Make, Model, Model Year)
- Electric Vehicle Type (BEV/PHEV)
- Electric Range
- Base MSRP
- Clean Alternative Fuel Vehicle (CAFV) Eligibility
- And more...

**Dataset Size:** 177,866 entries with 17 columns

## 🚀 Installation

### Prerequisites

Make sure you have Python 3.x installed on your system.

### Required Libraries

Install the required dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm joblib jupyter
```

Or install using requirements:

```bash
pip install -r requirements.txt
```

## 💻 Usage

1. Clone this repository:
```bash
git clone https://github.com/AMekhrza/Cars.git
cd Cars
```

2. Open the Jupyter notebook:
```bash
jupyter notebook cars.ipynb
```

3. Run all cells to execute the analysis

## 📁 Project Structure

```
Cars/
│
├── cars.ipynb                                  # Main Jupyter notebook with analysis
├── Electric_Vehicle_Population_Data (2).csv   # Dataset
├── output.png                                  # Visualization outputs
├── output1.png to output13.png                # Additional visualizations
└── README.md                                   # Project documentation
```

## 🔬 Analysis Workflow

The project follows these steps:

### 1. Data Loading and Exploration
- Load the electric vehicle dataset
- Perform initial data exploration (`.info()`, `.describe()`)
- Check for duplicate records

### 2. Data Preprocessing
- Handle missing values using mean imputation for numerical columns
- Handle missing values using mode imputation for categorical columns
- Encode categorical variables using Label Encoding

### 3. Feature Engineering
- Select important features:
  - Electric Range
  - Model Year
  - Electric Vehicle Type
  - Base MSRP
  - State
  - Make
  - Model

### 4. Exploratory Data Analysis
- Generate correlation matrix
- Create heatmap visualizations
- Analyze feature relationships

### 5. Dimensionality Reduction
- Apply PCA (Principal Component Analysis) to reduce features to 2 components
- Use SelectKBest for feature selection

### 6. Machine Learning Models

The following classification models are trained and evaluated:

- **Logistic Regression**
- **Support Vector Machine (SVM)**
- **K-Nearest Neighbors (KNN)**
- **XGBoost Classifier**
- **LightGBM Classifier**

### 7. Model Evaluation

Models are evaluated using:
- Accuracy Score
- Precision, Recall, and F1-Score
- Confusion Matrix
- ROC Curve and AUC
- Cross-validation with StratifiedKFold

## 📈 Results

The project generates multiple visualizations including:
- Correlation heatmaps
- ROC curves for each classifier
- Confusion matrices
- Feature importance plots
- Model performance comparisons

All visualizations are saved as PNG files (output.png through output13.png).

## 🛠️ Technologies Used

- **Python 3.x** - Programming language
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib & Seaborn** - Data visualization
- **Scikit-learn** - Machine learning algorithms
- **XGBoost** - Gradient boosting framework
- **LightGBM** - Light Gradient Boosting Machine
- **Jupyter Notebook** - Interactive development environment

## 📝 Key Insights

The analysis aims to:
- Understand the distribution and characteristics of electric vehicles
- Identify key factors influencing CAFV eligibility
- Build predictive models to classify vehicle eligibility
- Compare performance of different machine learning algorithms

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📄 License

This project is open source and available for educational and research purposes.

## 👤 Author

**AMekhrza**

## 🙏 Acknowledgments

- Dataset source: Electric Vehicle Population Data
- Machine learning libraries: Scikit-learn, XGBoost, LightGBM

---

*For questions or feedback, please open an issue in this repository.*
