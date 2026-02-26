# IKEA Furniture Analysis: Price Prediction & Discount Classification

[![R](https://img.shields.io/badge/R-4.0+-blue.svg)](https://www.r-project.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A statistical analysis project predicting IKEA furniture prices and identifying discounted products using regularized regression and classification techniques.

## 📋 Project Overview

This project analyzes 3,694 IKEA furniture products to answer two business questions:

1.  **What determines furniture prices?** → Regression models (R² = 0.74)
2.  **Which products will be discounted?** → Classification models (AUC = 0.71)

### Key Findings

| Task | Best Model | Performance | Key Insight |
|----|----|----|----|
| Price Prediction | Lasso Regression | R² = 0.742 | Dimensions and category explain 74% of price variance |
| Discount Classification | Logistic Regression | AUC = 0.709 | Discounts depend on business factors not in the data |

## 📁 Repository Structure

```         
ikea-furniture-analysis/
│
├── README.md                              # This file
├── StatisticsII_Tommaso_Accornero.qmd     # Main analysis (Quarto document)
├── StatisticsII_Tommaso_Accornero.html    # Rendered HTML report
├── ikea_data.csv                          # Dataset
│
├── reports/
│   └── Final_Report_Summary.pdf           # Executive summary (5 pages)
│
└── images/
    ├── price_distribution.png             # Price histograms
    ├── price_by_category.png              # Category boxplots
    ├── discount_distribution.png          # Discount bar chart
    ├── predicted_vs_actual.png            # Regression diagnostics
    └── roc_curves.png                     # Classification ROC curves
```

## 🛠️ Methods Used

### Data Preparation

-   Log transformation of price (right-skewed distribution)
-   Feature engineering: `volume`, `is_ikea_designer`
-   Stratified 80/20 train/test split
-   Centering and scaling for regularization

### Regression Models

-   Linear Regression (baseline)
-   Ridge Regression (α = 0)
-   Lasso Regression (α = 1)
-   Elastic Net (α optimized)

### Classification Models

-   Logistic Regression (baseline)
-   Ridge Logistic Regression
-   Lasso Logistic Regression

### Evaluation

-   10-fold Cross-Validation
-   Regression: RMSE, MAE, R²
-   Classification: AUC-ROC, Sensitivity, Specificity

## 📊 Results Summary

### Price Prediction (Regression)

| Model             | Test RMSE | Test R²   |
|-------------------|-----------|-----------|
| Linear Regression | 0.738     | 0.740     |
| Ridge             | 0.758     | 0.728     |
| **Lasso**         | **0.736** | **0.742** |
| Elastic Net       | 0.737     | 0.741     |

**Top Predictors:** Width (+0.98), Height (+0.76), Depth (+0.71), Volume (-0.73 correction term)

### Discount Classification

| Model        | Test AUC  |
|--------------|-----------|
| **Logistic** | **0.709** |
| Ridge        | 0.705     |
| Lasso        | 0.709     |

**Key Challenge:** Class imbalance (82% not discounted) led to high specificity (99.7%) but low sensitivity (5.4%)

## 🔍 Key Insights

1.  **Price is product-driven:** Physical attributes (size, category) strongly determine price
2.  **Discounts are business-driven:** Cannot be fully predicted from product attributes alone
3.  **Regularization provides minimal benefit:** Features capture genuine signal, not noise
4.  **Category-specific strategies exist:** Chests of drawers has minimal price effect but highest discount rate

## 📦 Dependencies

``` r
# Required R packages
install.packages(c(
  "tidyverse",
  "caret",
  "glmnet",
  "pROC",
  "DataExplorer",
  "car"
))
```

## 🚀 How to Run

1.  Clone the repository
2.  Open `StatisticsII_Tommaso_Accornero.qmd` in RStudio
3.  Ensure `ikea_data.csv` is in the same directory
4.  Click "Render" to generate the HTML report

## 📈 Future Improvements

-   Address class imbalance with SMOTE or threshold optimization
-   Incorporate material/quality data for better price prediction
-   Add temporal data (seasonality) for discount prediction
-   Test ensemble methods (Random Forest, XGBoost)

## 👤 Author

**Tommaso Accornero**

Statistics & Data Science II — University Assignment

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

-   Course: Statistics & Data Science II
-   Dataset: IKEA Furniture Dataset
-   Tools: R, Quarto, caret, glmnet
